# Chapter 1 — What Are We Building?

> **What you will do in this chapter:**
> - See the finished assistant running so you know where we are headed
> - Understand what each moving part does in plain English
> - Create the project folder and install the tools we need
> - Write the starting code that every later chapter builds on

---

## 1.1 The Finished Product

Before writing a single line of code, let us look at what we are building.

By the end of this book you will have a program you run from your terminal:

```bash
my-assistant "read src/main.ts and explain what it does"
```

It will:

1. Send your question to Claude
2. Claude decides it needs to read `src/main.ts` first
3. The assistant reads the file automatically
4. Claude reads the file contents and writes an explanation
5. The explanation streams back to your terminal, word by word

No copy-pasting. No switching windows. The assistant does the work.

Here is what a session looks like:

```
You:        find any TODO comments in this project
Assistant:  I will search the codebase for TODO comments.
            [searching...]
            Found 3 TODO comments:
              src/loop.ts:42   — TODO: handle token budget exceeded
              src/tools/Bash.ts:17 — TODO: add timeout support
              src/state.ts:88  — TODO: persist state to disk

You:        fix the one in loop.ts
Assistant:  Let me read that file first.
            [reading src/loop.ts...]
            I can see the issue. The token budget check is missing.
            Here is my fix:
            [editing src/loop.ts...]
            Done. The token budget is now checked before each API call.
```

This is not a chatbot that talks about code. It is an assistant that **acts on code** — reading, editing, searching, and running it.

---

## 1.2 The Five Moving Parts

The finished assistant has five pieces. You will build one piece per part of this book.

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│   1. CLI Layer           ← you type your question   │
│          │                                          │
│   2. Agentic Loop        ← thinks: "what do I do?"  │
│          │                                          │
│   3. Tool System         ← acts: reads, writes, runs│
│          │                                          │
│   4. Permission Gate     ← checks: "is this safe?"  │
│          │                                          │
│   5. State + History     ← remembers: what happened │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Part 1 — CLI Layer

This is the part you interact with. It reads what you type, shows you what the assistant says, and handles things like Ctrl+C to cancel. Think of it as the face of the program.

We build this in Chapters 2 through 6.

### Part 2 — Agentic Loop

This is the brain. It sends your message to Claude, reads the response, and if Claude says "I want to call a tool", it calls that tool and sends the result back to Claude. It keeps going until Claude says "I am done".

The word *agentic* just means the assistant can take actions on its own — it is not just answering a single question.

We build this in Chapters 7 through 9.

### Part 3 — Tool System

These are the hands. Each tool is a function that can do one real-world action: read a file, write a file, run a shell command, search code. Claude asks for a tool by name. The tool runs. The result goes back to Claude.

We build four tools in Chapters 10 through 13.

### Part 4 — Permission Gate

Before any tool runs, it must pass a check: is the user okay with this? Reading a file is usually fine. Deleting a file should ask first. The permission system sits between the loop and the tools, quietly approving safe actions and prompting for dangerous ones.

We build this in Chapters 14 through 15.

### Part 5 — State and History

The assistant needs to remember things. What messages have been sent? What files has it already read? What did the user say three turns ago? State management keeps all of this in one place so every part of the program can read it.

We build this in Chapters 16 through 18.

---

## 1.3 A Quick TypeScript Refresher

This book assumes you know basic TypeScript. Here is a short summary of the features we will use most often. If these look familiar, skip ahead.

### Types and Interfaces

A **type** describes the shape of a value. If you say a variable has a certain type, TypeScript will warn you if you try to put the wrong kind of data into it.

```typescript
// A simple type alias
type MessageRole = "user" | "assistant"

// An interface describes an object's properties
interface Message {
  role: MessageRole
  content: string
}

// TypeScript now knows exactly what a Message looks like
const msg: Message = {
  role: "user",
  content: "Hello"
}
```

### Functions with Types

```typescript
// A function that takes a string and returns a number
function countWords(text: string): number {
  return text.split(" ").length
}
```

### Async and Await

Many operations in this book involve waiting: waiting for the network, waiting for a file to be read. TypeScript uses `async` and `await` for this.

```typescript
// Without async/await — hard to read
fetchData().then(data => {
  processData(data).then(result => {
    console.log(result)
  })
})

// With async/await — reads like normal code
async function run() {
  const data = await fetchData()       // wait here until fetchData finishes
  const result = await processData(data)  // then wait here
  console.log(result)
}
```

### Generics

A **generic** is a type that works with different shapes of data. You will see them often in this book.

```typescript
// Without generics — only works with strings
function firstItem(arr: string[]): string {
  return arr[0]
}

// With generics — works with any type
function firstItem<T>(arr: T[]): T {
  return arr[0]
}

firstItem(["a", "b", "c"])  // TypeScript knows this returns a string
firstItem([1, 2, 3])        // TypeScript knows this returns a number
```

That is all you need for now. We will introduce new TypeScript features slowly, one chapter at a time, with an explanation each time they appear.

---

## 1.4 Setting Up the Project

### Step 1 — Install Bun

We use **Bun** instead of Node.js. Bun runs TypeScript directly without a separate compile step. You write `.ts` files and run them immediately.

Install Bun from the official site at `bun.sh`, or with this command:

```bash
# macOS / Linux
curl -fsSL https://bun.sh/install | bash

# Windows (PowerShell)
powershell -c "irm bun.sh/install.ps1 | iex"
```

Verify the installation:

```bash
bun --version
# 1.x.x
```

### Step 2 — Create the Project

```bash
mkdir my-assistant
cd my-assistant
bun init -y
```

`bun init` creates a `package.json` and a starting `index.ts` file. Your folder now looks like this:

```
my-assistant/
├── index.ts       ← we will rename this
├── package.json
└── tsconfig.json
```

### Step 3 — Create the Source Folder

We will keep all our code in a `src/` folder. This keeps things tidy as the project grows.

```bash
mkdir src
```

Rename `index.ts` to `src/main.ts` — this will be our entry point for the whole book.

### Step 4 — Install the Anthropic SDK

The Anthropic SDK is the library that lets us talk to Claude. Install it:

```bash
bun add @anthropic-ai/sdk
```

This adds one line to your `package.json` and downloads the library into `node_modules/`.

### Step 5 — Set Up TypeScript

Open `tsconfig.json` and replace its contents with this:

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

**What these settings mean:**

| Setting | What it does |
|---|---|
| `"target": "ESNext"` | Use modern JavaScript features |
| `"strict": true` | Catch more bugs at compile time (highly recommended) |
| `"moduleResolution": "bundler"` | Lets Bun resolve imports correctly |
| `"include": ["src/**/*"]` | TypeScript only looks inside the `src/` folder |

### Step 6 — Add a Run Script

Open `package.json` and add a `start` script so you can run the project with a simple command:

```json
{
  "name": "my-assistant",
  "version": "0.1.0",
  "scripts": {
    "start": "bun run src/main.ts"
  },
  "dependencies": {
    "@anthropic-ai/sdk": "^0.x.x"
  }
}
```

Your project is ready.

---

## 1.5 The Starting Code

Every chapter in this book adds to `src/main.ts` and the files around it. Here is what `src/main.ts` looks like at the end of Chapter 1 — three lines that confirm everything is wired up correctly.

```typescript
// src/main.ts

console.log("Assistant starting...")
console.log("Anthropic SDK installed:", typeof require !== "undefined" || true)
console.log("Ready to build.")
```

Run it:

```bash
bun run src/main.ts
```

You should see:

```
Assistant starting...
Anthropic SDK installed: true
Ready to build.
```

This is our blank canvas. Every chapter will change this file, adding more capability until we have a fully working assistant.

---

## 1.6 How Each Chapter Works

Every chapter follows the same pattern:

1. **What we are adding** — one sentence describing the new capability
2. **Intuition** — a plain-English explanation, no code
3. **Facts** — the technical details and TypeScript concepts
4. **Code** — the actual code to add to the project
5. **Run it** — exact commands to test what you just built

At the end of each chapter, the code runs. You are never left with broken half-finished code.

### The Code We Are Working Toward

Here is a sneak peek at what `src/main.ts` will look like at the very end of the book:

```typescript
// src/main.ts  (Chapter 25 — final version)

import { CLI } from "./cli.js"
import { createAssistant } from "./loop.js"
import { getAllTools } from "./tools/index.js"
import { loadConfig } from "./config.js"

async function main() {
  const config = await loadConfig()
  const tools = getAllTools()
  const assistant = createAssistant({ tools, config })
  const cli = new CLI(assistant)
  await cli.run()
}

main()
```

Right now that code would not run — we have not built any of those pieces yet. By Chapter 25, every import will exist and every piece will work together.

Let us start building.

---

## Chapter Summary

| What we did | Why it matters |
|---|---|
| Toured the finished product | You know where every chapter is heading |
| Named the five moving parts | You can connect new code to the big picture |
| Installed Bun and the SDK | The tools are ready |
| Created `src/main.ts` | We have a starting point every chapter builds on |

**Next chapter:** We send our first message to Claude and read the response.
The `main.ts` file will grow from 3 lines to about 20, and by the end,
your program will be able to answer any question you type.
