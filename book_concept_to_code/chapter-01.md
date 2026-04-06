# Chapter 1 — Anatomy of a Coding Assistant

> **What you will build in this chapter:**
> The project skeleton — `package.json`, `tsconfig.json`, and a `src/main.ts`
> that confirms every dependency is installed and prints "Assistant ready."
>
> **TypeScript concepts introduced:** interfaces, union types, `async/await`
>
> **End of chapter:** `bun run src/main.ts` runs without errors.

---

## 1.1 What Are We Building?

Imagine a colleague who sits next to you while you code. You say "find all the places where we call this function" and they immediately search the codebase and show you. You say "run the tests and tell me what broke" and they do it. You say "edit line 42 to fix the off-by-one error" and they make the change.

That is what we are building. Not a chatbot that talks *about* code. An assistant that *acts on* code — reading files, running commands, searching, editing — automatically, based on what you ask in plain English.

By the end of this book you will type:

```bash
my-assistant "find all TODO comments and file a GitHub issue for each one"
```

And the assistant will search the codebase, read each comment, and create the issues — without you doing anything else.

The key difference from a regular chatbot: a chatbot has one turn — you send a message, the model replies, done. A coding assistant has an **agentic loop** — the model can request actions called *tools*, see their results, and keep going across multiple steps until the job is done. The word *agentic* comes from *agency* — the ability to act in the world, not just describe it.

Here is what a completed turn looks like in data form. You do not need to understand every line yet — we will build each piece chapter by chapter:

```typescript
// You type a question
{ role: "user", content: "list all .ts files in src/" }

// The model responds — and requests a tool call
{ role: "assistant", content: [
  { type: "text",     text: "I will search the src/ folder." },
  { type: "tool_use", id: "t1", name: "Glob",
    input: { pattern: "src/**/*.ts" } }
]}

// The tool runs and its result comes back as a user message
{ role: "user", content: [
  { type: "tool_result", tool_use_id: "t1",
    content: "src/main.ts\nsrc/cli.ts\nsrc/query.ts" }
]}

// The model reads the result and gives a final answer
{ role: "assistant", content: [
  { type: "text", text: "Found 3 TypeScript files: main.ts, cli.ts, query.ts" }
]}
```

Notice the pattern: **ask → act → observe → answer**. The model does not just reply — it requests actions, sees their results, and reasons over them. That loop is the soul of a coding assistant.

---

## 1.2 The Five Layers

The assistant is built in five layers. A message enters at the bottom and travels upward through each one. Each layer does exactly one job and passes the result to the next. No layer skips ahead or reaches behind.

```
┌─────────────────────────────────────────────────────────┐
│  Layer 5 │  State + History   │  remembers everything   │
│  Layer 4 │  Permission Gate   │  "is this safe to do?"  │
│  Layer 3 │  Tool System       │  reads, writes, runs    │
│  Layer 2 │  Agentic Loop      │  thinks: "what next?"   │
│  Layer 1 │  CLI Layer         │  you type, it displays  │
└─────────────────────────────────────────────────────────┘
```

Each layer communicates with the one above it only through return values or streamed events — there are no hidden globals that layers reach into. This means each layer can be built, tested, and understood on its own.

| Layer | File we will build | Built in |
|---|---|---|
| CLI Layer | `src/cli.tsx` | Chapters 4–6 |
| Agentic Loop | `src/query.ts`, `src/QueryEngine.ts` | Chapters 7–9 |
| Tool System | `src/tools.ts`, `src/tools/*.ts` | Chapters 9–16 |
| Permission Gate | `src/permissions.ts` | Chapters 17–19 |
| State + History | `src/state.ts`, `src/history.ts` | Chapters 26–28 |

Here is the final `src/main.ts` — the file you will have at the end of the book. Every import is a file you will have built in a previous chapter:

```typescript
// src/main.ts  ← what this looks like in Chapter 34

import { CLI }            from "./cli.js"           // Ch 5
import { QueryEngine }    from "./QueryEngine.js"   // Ch 8
import { getAllTools }    from "./tools.js"          // Ch 9
import { loadConfig }     from "./config/index.js"  // Ch 28
import { createAppState } from "./state.js"          // Ch 26

async function main() {
  const config  = await loadConfig()
  const tools   = getAllTools()
  const state   = createAppState({ config })
  const engine  = new QueryEngine({ tools, state, config })
  const cli     = new CLI(engine)

  await cli.run()
}

main()
```

Right now none of those imports exist. By Chapter 34, every one of them will. Each chapter adds one piece.

---

## 1.3 The Agentic Loop Up Close

The agentic loop is the most important idea in this book. Picture it as a conversation where Claude is allowed to say "hold on, let me check something first" — and then actually go check it — before giving you an answer. The loop keeps going until Claude has nothing left to check.

In code, this is a `while(true)` that exits when the model's response has no pending tool calls. Every iteration follows the same sequence: send messages → receive response → if the model wants a tool, run it → append the result → loop again. Each pass through the loop is called a **turn**. A single user message like "find all bugs and fix them" might produce dozens of turns.

```typescript
// src/query.ts  ← we build this in Chapter 8

async function* queryLoop(messages: Message[], tools: Tool[]) {
  while (true) {
    // 1. Send the current message history to Claude
    const response = await callClaude(messages, tools)

    // 2. Add Claude's response to the history
    messages.push(response)

    // 3. If Claude is done, stop
    if (response.stop_reason === "end_turn") {
      return
    }

    // 4. If Claude wants a tool, run it and append the result
    if (response.stop_reason === "tool_use") {
      const toolResults = await runTools(response.content, tools)

      messages.push({ role: "user", content: toolResults })

      // 5. Loop — Claude will read the result and continue
    }
  }
}
```

The `async function*` syntax makes this an **async generator** — a function that can produce a stream of values over time rather than returning one value and stopping. We cover generators fully in Chapter 8. For now, just read the structure: loop, call, check, act, repeat.

---

## 1.4 How Tools Work

A tool is a well-labelled capability: it has a name, a description of what it does, a list of inputs it needs, and a clear output. Claude reads those labels and decides which tool to request and what inputs to give it. The loop then runs the tool and hands the result back to Claude.

The critical point: **Claude never runs the tool itself**. It only *requests* that a tool be run. The loop decides whether to actually do it — after checking permissions. This separation is what makes the permission system possible.

Every tool implements the same `Tool` interface — a TypeScript contract that every tool must satisfy:

```typescript
// src/Tool.ts  ← we build this in Chapter 9

import { z } from "zod"

// T = the shape of inputs this tool accepts
// U = the shape of output this tool produces
interface Tool<T extends z.ZodTypeAny, U = string> {

  // The name Claude uses when it requests this tool
  name: string

  // Zod schema: defines valid inputs AND generates the JSON schema sent to the API
  inputSchema: T

  // The actual work — runs after validation and permission checks pass
  call(input: z.infer<T>): Promise<U>

  // Can this run in parallel with other read-only tools?
  isConcurrencySafe(input: z.infer<T>): boolean

  // Allow automatically, deny automatically, or ask the user?
  checkPermissions(input: z.infer<T>): Promise<"allow" | "deny" | "ask">

  // What Claude reads in the system prompt to know this tool exists
  description(): string
}
```

Here is a concrete tool that satisfies that interface — a simple file reader:

```typescript
// src/tools/FileReadTool.ts  ← we build this in Chapter 12

import { z } from "zod"
import { readFile } from "fs/promises"

const schema = z.object({
  path: z.string().describe("The file path to read")
})

export const FileReadTool: Tool<typeof schema> = {
  name: "ReadFile",
  inputSchema: schema,

  isConcurrencySafe: () => true,       // safe to run alongside other reads
  checkPermissions: async () => "allow", // reading always gets auto-approval

  async call({ path }) {
    const content = await readFile(path, "utf-8")
    return content
  },

  description: () =>
    "Read the contents of a file. Use this to inspect source code before editing."
}
```

`isConcurrencySafe` returning `true` means if Claude requests three file reads at once, the loop can run all three in parallel instead of waiting for each one to finish. A tool like `BashTool` returns `false` — shell commands can change state so they must always run one at a time.

---

## 1.5 The Tool Registry

A tool that is not registered is invisible to Claude. The registry is a plain TypeScript array — the single list of tools the model is told about before each conversation. Before every session starts, this list is sent to the API so Claude knows what actions are available. Tools not in the list simply do not exist from Claude's perspective.

```typescript
// src/tools.ts  ← we build this in Chapter 9

import { FileReadTool } from "./tools/FileReadTool.js"
import { FileEditTool } from "./tools/FileEditTool.js"
import { BashTool }     from "./tools/BashTool.js"
import { GlobTool }     from "./tools/GlobTool.js"
import { GrepTool }     from "./tools/GrepTool.js"
import { WebFetchTool } from "./tools/WebFetchTool.js"

export function getAllTools() {
  return [
    FileReadTool,
    FileEditTool,
    BashTool,
    GlobTool,
    GrepTool,
    WebFetchTool,
    // More tools added in later chapters...
  ]
}
```

The loop calls `getAllTools()`, filters out any tool whose `isEnabled()` returns false, and passes the rest to the API. In later chapters we will also append tools from MCP servers dynamically at session start.

---

## 1.6 The Central State Object

A long-running application needs one place where the current truth lives — what model is selected, what tasks are running, what files have been read this turn. Without a single source of truth, different parts of the program end up with different ideas of what is happening, and bugs follow.

`AppState` is that single source of truth. It is **deeply immutable** — you can never write `state.model = "new-model"` directly. Instead you always call `setState(prev => ({ ...prev, model: "new-model" }))`. Deep immutability is enforced by a TypeScript mapped type called `DeepImmutable<T>` that makes every property — including nested ones — `readonly`. If state changes unexpectedly, you have one place to look: wherever `setState` was called.

```typescript
// src/state.ts  ← we build this in Chapter 26

// Makes every property readonly, all the way down
type DeepImmutable<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepImmutable<T[K]> : T[K]
}

type AppState = DeepImmutable<{
  model:        string
  verbose:      boolean
  totalCostUSD: number
  messages:     Message[]
  tools:        Tool<any>[]
}>

// The only way to change state — always pass an updater function
function setState(
  current: AppState,
  updater: (prev: AppState) => AppState
): AppState {
  return updater(current)
}

// Usage
const state = createAppState({ model: "claude-opus-4-6", verbose: false })

const updated = setState(state, prev => ({
  ...prev,
  totalCostUSD: prev.totalCostUSD + 0.002
}))
```

---

## 1.7 Messages: The Universal Data Format

Every event in the assistant — your question, Claude's answer, a tool being called, a tool's result — is represented as a message. Messages are the single data format flowing through the whole system. Because everything is a message, any conversation can be logged, replayed, summarized, or inspected as plain data.

Messages follow the Anthropic API format: every message has a `role` of either `"user"` or `"assistant"`. User messages carry your text, images, or tool results. Assistant messages carry Claude's text and any tool call requests.

```typescript
// src/types.ts  ← we build this in Chapter 3

type Role = "user" | "assistant"

type TextBlock = {
  type: "text"
  text: string
}

// A tool call — Claude saying "I want to run this tool with these inputs"
type ToolUseBlock = {
  type:  "tool_use"
  id:    string    // unique ID for this call
  name:  string    // which tool to run
  input: unknown   // arguments, validated by the tool's Zod schema
}

// A tool result — the output of a tool run
type ToolResultBlock = {
  type:        "tool_result"
  tool_use_id: string  // links back to the ToolUseBlock above
  content:     string  // the tool's output
}

type Message = {
  role:    Role
  content: string | TextBlock[] | ToolUseBlock[] | ToolResultBlock[]
}
```

A full question-answer cycle in message form:

```typescript
// 1. You ask
{ role: "user", content: "How many lines does src/main.ts have?" }

// 2. Claude requests a file read
{ role: "assistant", content: [
  { type: "text",     text: "Let me check." },
  { type: "tool_use", id: "t1", name: "ReadFile",
    input: { path: "src/main.ts" } }
]}

// 3. Tool result appended
{ role: "user", content: [
  { type: "tool_result", tool_use_id: "t1", content: "42 lines" }
]}

// 4. Claude answers
{ role: "assistant", content: [
  { type: "text", text: "src/main.ts has 42 lines." }
]}
```

---

## 1.8 Setting Up the Project

Now we build the starting point. Every later chapter adds to what we create here.

### Step 1 — Install Bun

Bun runs TypeScript directly — no separate compile step needed.

```bash
# macOS / Linux
curl -fsSL https://bun.sh/install | bash

# Windows (PowerShell)
powershell -c "irm bun.sh/install.ps1 | iex"

# Verify
bun --version
```

### Step 2 — Create the Project

```bash
mkdir my-assistant
cd my-assistant
bun init -y
mkdir src
```

### Step 3 — Install the Anthropic SDK

```bash
bun add @anthropic-ai/sdk
```

### Step 4 — Configure TypeScript

Replace `tsconfig.json` with:

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "outDir": "./dist"
  },
  "include": ["src/**/*"]
}
```

| Setting | What it does |
|---|---|
| `"strict": true` | Catches more bugs at compile time — always enable this |
| `"target": "ESNext"` | Use modern JavaScript features |
| `"moduleResolution": "bundler"` | Lets Bun resolve imports correctly |

### Step 5 — Add Run Scripts

Edit `package.json`:

```json
{
  "name": "my-assistant",
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "start": "bun run src/main.ts",
    "dev":   "bun --watch run src/main.ts"
  },
  "dependencies": {
    "@anthropic-ai/sdk": "^0.54.0"
  }
}
```

The `dev` script restarts automatically whenever you save a file.

### Step 6 — Write `src/main.ts`

```typescript
// src/main.ts
// Chapter 1 starting point — every chapter builds on this file.

import Anthropic from "@anthropic-ai/sdk"

async function main() {
  const client = new Anthropic()

  console.log("Assistant ready.")
  console.log("SDK version:", Anthropic.VERSION)
  console.log("Model target: claude-opus-4-6")
}

main()
```

### Step 7 — Run It

```bash
bun run src/main.ts
```

Expected output:

```
Assistant ready.
SDK version: 0.54.0
Model target: claude-opus-4-6
```

If you see an error about a missing API key:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
bun run src/main.ts
```

The project is running. This is the canvas every chapter paints on.

---

## Chapter Summary

| Concept | Key takeaway |
|---|---|
| Chatbot vs. assistant | An assistant has an agentic loop — it acts, not just talks |
| The five layers | CLI → Loop → Tools → Permissions → State, each with one job |
| The agentic loop | `while(true)`: call → check → act → repeat until done |
| The Tool interface | Every tool: name, schema, `call()`, permissions, concurrency flag |
| The tool registry | A plain array — Claude only knows what is in it |
| AppState | One deeply-immutable object; updated with `setState(prev => ...)` |
| Messages | Every event is a message — plain data you can log and replay |
| Project setup | Bun + TypeScript strict mode + `@anthropic-ai/sdk` |

**Next chapter:** We send our first real message to Claude.
`src/main.ts` grows from 10 lines to about 30, and by the end
your program answers any question you type as a command-line argument.
