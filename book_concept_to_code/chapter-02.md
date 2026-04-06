# Chapter 2 — Project Setup with Bun and TypeScript

> **What you will build in this chapter:**
> A script that reads a question from the command line, sends it to Claude,
> and prints the response — the simplest possible proof that everything works.
>
> **TypeScript concepts introduced:** type narrowing, `string | undefined`, strict null checks
>
> **End of chapter:** `bun run src/main.ts "hello"` prints Claude's reply.

---

## 2.1 Why Bun?

Most TypeScript projects use Node.js with a separate compiler step: you write `.ts` files, run `tsc` to compile them to `.js`, then run the output with Node. That is two steps every time you change anything. Bun collapses them into one — it runs TypeScript directly, with no compile step at all.

Beyond speed, Bun includes a bundler, a test runner, and a package manager all in one binary. We use one specific Bun feature — `bun:bundle` — to eliminate dead code at build time. You will see this in a moment.

The practical difference when working on this project: you save a file, run `bun run src/main.ts`, and your changes are live immediately.

---

## 2.2 Strict Mode TypeScript

When we set `"strict": true` in `tsconfig.json`, TypeScript turns on a collection of checks that are all off by default. The most important one is **strict null checking**: TypeScript will refuse to compile code that might accidentally use a value that could be `undefined` or `null`.

Here is a concrete example. Without strict mode, this compiles fine but crashes at runtime:

```typescript
// Without strict mode — TypeScript allows this, but it crashes if args[0] is undefined
const flag = process.argv[2]
console.log(flag.toUpperCase())  // 💥 TypeError if no argument was passed
```

With strict mode, TypeScript catches it before you ever run the code:

```typescript
// With strict mode — TypeScript shows an error at the flag.toUpperCase() line:
// "Object is possibly 'undefined'."
const flag = process.argv[2]   // TypeScript infers: string | undefined
console.log(flag.toUpperCase()) // ❌ won't compile
```

To fix it, you must explicitly handle the `undefined` case:

```typescript
const flag = process.argv[2]

if (flag === undefined) {
  console.log("No argument provided")
} else {
  console.log(flag.toUpperCase())  // ✅ TypeScript now knows flag is a string
}
```

After the `if` check, TypeScript **narrows** the type of `flag` from `string | undefined` to just `string`. This pattern — checking for a value before using it — is called **type narrowing** and you will see it throughout the book.

Strict mode feels restrictive at first. By Chapter 5 you will wonder how you coded without it.

---

## 2.3 Lazy Imports for Fast Startup

A common frustration with large CLI tools is that they take a second or two to respond even to simple commands like `--version`. The reason is usually that the whole application is loaded before anything happens.

The fix is **lazy imports**: instead of putting all your `import` statements at the top of the file, you move the heavy ones inside the functions that actually need them. JavaScript's `await import(...)` syntax makes this possible — it loads a module only when that line of code runs.

Here is how the Claude Code entry point handles this. The `--version` flag exits before loading *anything*:

```typescript
// src/entrypoints/cli.tsx (from the Claude Code source)

async function main(): Promise<void> {
  const args = process.argv.slice(2)

  // Fast path: exit immediately, zero imports loaded
  if (args[0] === '--version') {
    console.log('1.0.0')
    return
  }

  // Only now do we load the heavy stuff — only if we actually need it
  const { startREPL } = await import('./repl.js')
  await startREPL(args)
}
```

For our project, startup time is not critical yet. But the pattern is worth learning early because it shapes how you structure every module: **only load what you need, when you need it**.

---

## 2.4 Feature Flags with `bun:bundle`

Bun has a feature called `feature()` from `bun:bundle`. It looks like a runtime function call but it is actually resolved **at build time** — Bun replaces `feature('SOME_FLAG')` with either `true` or `false` when bundling, and any code inside a dead branch is removed from the output entirely.

This is called **dead code elimination**. You use it to ship optional or experimental features that only exist in certain builds, without any runtime overhead.

```typescript
import { feature } from 'bun:bundle'

// In a production build where COORDINATOR_MODE is disabled,
// the entire block below is removed from the bundle.
// The final binary does not contain that code at all.
if (feature('COORDINATOR_MODE')) {
  const { startCoordinator } = await import('./coordinator.js')
  await startCoordinator()
}
```

In the Claude Code source this is used to gate features like the multi-agent coordinator, the remote bridge mode, and debug utilities — none of which appear in the public build:

```typescript
// src/entrypoints/cli.tsx
import { feature } from 'bun:bundle'

if (feature('DUMP_SYSTEM_PROMPT') && args[0] === '--dump-system-prompt') {
  // This entire block is cut from the release build
  const { getSystemPrompt } = await import('../constants/prompts.js')
  const prompt = await getSystemPrompt([], model)
  console.log(prompt.join('\n'))
  return
}
```

We will not use `feature()` heavily in our project, but knowing it exists explains why the Claude Code source looks the way it does — the conditional imports you see are not bugs, they are intentional build-time gates.

---

## 2.5 Reading the Command Line

Before we can send anything to Claude, we need to read what the user typed. Node.js and Bun both expose command-line arguments through `process.argv`, which is an array of strings.

```typescript
// If you run: bun run src/main.ts "explain recursion"
// Then process.argv looks like:
// [ "/path/to/bun", "/path/to/src/main.ts", "explain recursion" ]
//     index 0             index 1                  index 2
```

The first two entries are always the runtime and the script path. The user's arguments start at index 2. So `process.argv.slice(2)` gives you just the arguments the user typed.

For our Chapter 2 goal — send a single question to Claude — we just need to grab `process.argv[2]`:

```typescript
const args = process.argv.slice(2)
const question = args[0]  // TypeScript infers: string | undefined
```

Because `args[0]` might not exist (the user ran the script with no arguments), TypeScript infers its type as `string | undefined`. That is strict mode doing its job. We handle it before proceeding:

```typescript
if (!question) {
  console.error("Usage: bun run src/main.ts \"your question\"")
  process.exit(1)
}

// After this check, TypeScript knows question is a string (not undefined)
```

---

## 2.6 Your First API Call

The Anthropic SDK exposes a `messages.create()` method. You give it a model name, a maximum number of tokens to generate, and an array of messages. It returns a response object with a `content` array.

The messages array follows the same format we saw in Chapter 1: each message has a `role` (`"user"` or `"assistant"`) and a `content` field. For a simple question, we send one user message:

```typescript
import Anthropic from "@anthropic-ai/sdk"

const client = new Anthropic()
// The SDK automatically reads process.env.ANTHROPIC_API_KEY

const response = await client.messages.create({
  model: "claude-opus-4-6",
  max_tokens: 1024,
  messages: [
    { role: "user", content: "What is recursion?" }
  ]
})
```

The response object has a `content` array. Each item in the array has a `type` field — it can be `"text"`, `"tool_use"`, or others we will encounter later. For now we only care about text:

```typescript
// response.content looks like:
// [{ type: "text", text: "Recursion is..." }]

const firstBlock = response.content[0]

if (firstBlock.type === "text") {
  console.log(firstBlock.text)
}
```

The `if (firstBlock.type === "text")` check is type narrowing again. Before the check, TypeScript knows `firstBlock` could be a text block, a tool use block, or several other shapes. After the check, TypeScript knows it is specifically a text block and allows you to access `.text` safely.

---

## 2.7 Putting It Together

Now we update `src/main.ts` from where we left it in Chapter 1. Delete everything in the file and replace it with this:

```typescript
// src/main.ts
// Chapter 2 — sends a question to Claude and prints the answer

import Anthropic from "@anthropic-ai/sdk"

async function main() {
  // Read the question from the command line
  const args = process.argv.slice(2)
  const question = args[0]

  // Require a question — exit with a helpful message if none provided
  if (!question) {
    console.error('Usage: bun run src/main.ts "your question here"')
    process.exit(1)
  }

  // Create the API client — reads ANTHROPIC_API_KEY from the environment
  const client = new Anthropic()

  console.log("Asking Claude...")

  // Send the question
  const response = await client.messages.create({
    model: "claude-opus-4-6",
    max_tokens: 1024,
    messages: [
      { role: "user", content: question }
    ]
  })

  // Print the answer
  const firstBlock = response.content[0]

  if (firstBlock.type === "text") {
    console.log("\nClaude:", firstBlock.text)
  }
}

main()
```

Run it:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
bun run src/main.ts "What is a coding assistant?"
```

You should see:

```
Asking Claude...

Claude: A coding assistant is a tool that helps developers write, understand,
and improve code. Unlike a simple chatbot, a coding assistant can take actions
directly in your codebase — reading files, running commands, and making edits
based on your instructions...
```

The program works. It reads a question, calls the API, and prints the response. From here, every chapter builds on this foundation.

---

## 2.8 Understanding the Response Object

Before moving on, it is worth understanding what `response` actually contains. Knowing its shape will save you time debugging later.

```typescript
// The full structure of a response from messages.create()
{
  id:           "msg_01XFDUDYJgAACzvnptvVoYEL",
  type:         "message",
  role:         "assistant",
  model:        "claude-opus-4-6",
  stop_reason:  "end_turn",   // why Claude stopped — we use this in the agentic loop
  stop_sequence: null,
  usage: {
    input_tokens:  12,         // tokens in your messages (affects cost)
    output_tokens: 143,        // tokens in Claude's response (affects cost)
  },
  content: [
    {
      type: "text",
      text: "A coding assistant is..."
    }
  ]
}
```

Two fields matter a lot for later chapters:

- **`stop_reason`** tells you *why* Claude stopped. `"end_turn"` means it finished naturally. `"tool_use"` means it wants to call a tool — that is the signal our agentic loop will watch for in Chapter 8.
- **`usage`** tracks token consumption. Input tokens are the messages you sent. Output tokens are what Claude generated. Both cost money, and tracking them helps you manage cost in Chapter 11.

Let us log the usage so we can see it:

```typescript
// Add this at the end of main(), before closing the function
console.log(
  `\nTokens used — input: ${response.usage.input_tokens}, ` +
  `output: ${response.usage.output_tokens}`
)
```

Run it again and you will see:

```
Asking Claude...

Claude: A coding assistant is...

Tokens used — input: 12, output: 143
```

---

## 2.9 Handling Errors

The API can fail — bad network, invalid key, rate limit exceeded, model overloaded. Right now the program will crash with an unhandled promise rejection if any of those happen. We should catch errors and print something useful.

The Anthropic SDK throws typed errors. The most common ones are:

- `AuthenticationError` — the API key is wrong or missing
- `RateLimitError` — too many requests in a short time
- `APIError` — a general API error with a `status` code and `message`

```typescript
// src/main.ts — updated main() with error handling

import Anthropic from "@anthropic-ai/sdk"

async function main() {
  const args = process.argv.slice(2)
  const question = args[0]

  if (!question) {
    console.error('Usage: bun run src/main.ts "your question here"')
    process.exit(1)
  }

  const client = new Anthropic()

  console.log("Asking Claude...")

  try {
    const response = await client.messages.create({
      model: "claude-opus-4-6",
      max_tokens: 1024,
      messages: [{ role: "user", content: question }]
    })

    const firstBlock = response.content[0]

    if (firstBlock.type === "text") {
      console.log("\nClaude:", firstBlock.text)
    }

    console.log(
      `\nTokens used — input: ${response.usage.input_tokens}, ` +
      `output: ${response.usage.output_tokens}`
    )

  } catch (error) {
    if (error instanceof Anthropic.AuthenticationError) {
      console.error("Error: Invalid API key. Check your ANTHROPIC_API_KEY.")
    } else if (error instanceof Anthropic.RateLimitError) {
      console.error("Error: Rate limit hit. Wait a moment and try again.")
    } else if (error instanceof Anthropic.APIError) {
      console.error(`API error ${error.status}: ${error.message}`)
    } else {
      // Unknown error — rethrow so we still see the stack trace
      throw error
    }
    process.exit(1)
  }
}

main()
```

The `instanceof` checks are another form of type narrowing. When you write `error instanceof Anthropic.AuthenticationError`, TypeScript narrows the type of `error` from the generic `unknown` to the specific `AuthenticationError` class — which means you can access its properties like `.message`, `.status`, and `.headers` safely.

---

## Chapter Summary

| Concept | Key takeaway |
|---|---|
| Bun | Runs TypeScript directly — no compile step, one tool for everything |
| Strict mode | Forces you to handle `undefined` before using a value — catches real bugs |
| Type narrowing | An `if` check that eliminates a type possibility lets TypeScript trust the remaining type |
| Lazy imports | `await import(...)` loads a module only when needed — keeps startup fast |
| Feature flags | `feature()` from `bun:bundle` removes unused code at build time, not runtime |
| `process.argv` | Arguments start at index 2; always type-guard before using them |
| `messages.create()` | The core SDK call — takes `model`, `max_tokens`, and `messages` |
| `stop_reason` | `"end_turn"` means done; `"tool_use"` means the agent loop needs to act |
| `usage` | Tracks input and output tokens — the foundation of cost tracking |
| Error handling | `instanceof` checks narrow the error type and let you handle each case cleanly |

The `src/main.ts` file now takes a question, calls the API, and prints a response. In the next chapter we will define the type system that gives every piece of data — messages, tools, state — a precise shape that TypeScript can check throughout the whole project.
