# Chapter 5 — Building the CLI Layer

> **What you will build in this chapter:**
> `src/cli.ts` — a CLI that accepts a prompt as a positional argument for
> one-shot use, or opens the interactive UI from Chapter 4 when run with
> no arguments.
>
> **TypeScript concepts introduced:** function overloads, optional properties,
> `unknown` vs `any`, utility type `Partial<T>`
>
> **End of chapter:** `my-assistant "explain this file"` and
> `my-assistant` (interactive REPL) both work.

---

## 5.1 What a CLI Framework Does For You

In Chapter 2 we read arguments with `process.argv.slice(2)` — a raw array of strings. That works for one flag, but falls apart once you have multiple options, some with values, some boolean, some with defaults, some mutually exclusive. Parsing `["--model", "opus", "--verbose", "--output-format", "json", "explain this code"]` by hand while handling every edge case is several hundred lines of code.

Commander.js does all of it. You declare what flags and arguments your program accepts, and it produces a typed object with the parsed values. It also generates `--help` output automatically, validates choices, reports errors for unrecognised flags, and handles the `--` Unix separator convention.

Install Commander and its TypeScript typings package:

```bash
bun add commander @commander-js/extra-typings
```

The `@commander-js/extra-typings` package replaces Commander's default types with a version that propagates the shape of your options through to the `.action()` callback. Without it, Commander's callback receives `any`. With it, TypeScript knows the exact shape of every parsed option.

---

## 5.2 Creating the Program

A Commander program starts with a `Command` object. You chain methods on it to declare its name, description, version, flags, and positional arguments:

```typescript
// src/cli.ts

import { Command, Option, InvalidArgumentError } from "@commander-js/extra-typings"

const program = new Command()
  .name("my-assistant")
  .description("A coding assistant that reads, edits, and runs your code")
  .version("0.1.0", "-v, --version", "Print the version number")
  .enablePositionalOptions()  // allows -- separator and mixing flags with args
```

`.enablePositionalOptions()` tells Commander to stop parsing flags once it sees a positional argument or `--`. Without it, `my-assistant "hello" --verbose` would fail because Commander sees `--verbose` after the positional argument.

---

## 5.3 Defining Flags

Flags come in two forms: boolean flags that are either present or absent, and value flags that take an argument. Both are declared with `.option()` or `.addOption()`:

```typescript
program
  // Boolean flag — present means true, absent means undefined
  .option("--verbose", "Show detailed logs", () => true)

  // Value flag — takes a string argument
  .option("--model <model>", "Model to use (e.g. claude-opus-4-6)")

  // Value flag with a default
  .option("--max-tokens <n>", "Maximum tokens to generate", "1024")

  // Boolean flag with short form
  .option("-p, --print", "Print response and exit without opening UI", () => true)
```

The string passed to `.option()` defines the flag syntax. Angle brackets `<value>` mean the argument is required. Square brackets `[value]` mean it is optional. The third argument is the default value or a parser function.

For flags with constrained choices, `.addOption()` with the `Option` class gives you `.choices()` validation and a cleaner error message than doing it manually:

```typescript
// src/cli.ts — from the Claude Code source pattern

program
  .addOption(
    new Option(
      "--output-format <format>",
      'Output format: "text" (default), "json", or "stream-json"'
    ).choices(["text", "json", "stream-json"])
  )
```

If the user passes `--output-format xml`, Commander rejects it immediately with a clear error before your code ever runs. The Claude Code source uses the same pattern for its `--output-format` and `--effort` flags:

```typescript
// src/main.tsx (from the Claude Code source)

.addOption(
  new Option("--effort <level>", "Effort level for the current session")
    .argParser((rawValue: string) => {
      const value = rawValue.toLowerCase()
      const allowed = ["low", "medium", "high", "max"]
      if (!allowed.includes(value)) {
        throw new InvalidArgumentError(`Must be one of: ${allowed.join(", ")}`)
      }
      return value
    })
)
```

`InvalidArgumentError` is a Commander class that formats the error consistently with Commander's other error messages.

---

## 5.4 Positional Arguments

A positional argument is an unnamed value at a specific position in the command line. The user's question is a positional argument — it has no flag, it is just the bare text after the program name:

```bash
my-assistant "explain this function"
#             ^^^^^^^^^^^^^^^^^^^^^ positional argument
```

Declare it with `.argument()`. Square brackets make it optional — without them it is required:

```typescript
program
  .argument("[prompt]", "Your question or instruction")
```

The argument name inside the brackets becomes the property name in the parsed result. `[prompt]` means an optional positional argument called `prompt`.

---

## 5.5 The Action Handler and Typed Options

`.action()` is where the program runs. Commander passes the parsed positional arguments first, then the options object. With `@commander-js/extra-typings`, TypeScript infers the exact type of the options from the `.option()` declarations above:

```typescript
// src/cli.ts

program
  .argument("[prompt]", "Your question or instruction")
  .option("--verbose",                   "Show detailed logs",       () => true)
  .option("--model <model>",             "Model to use")
  .option("-p, --print",                 "Print and exit",           () => true)
  .addOption(
    new Option("--output-format <fmt>", "Output format")
      .choices(["text", "json"] as const)
  )
  .action(async (prompt, options) => {
    // TypeScript knows:
    // prompt          — string | undefined
    // options.verbose — true | undefined
    // options.model   — string | undefined
    // options.print   — true | undefined

    if (options.print) {
      await runOnce(prompt, options)
    } else {
      await runInteractive(options)
    }
  })
```

The `options` object only contains what was actually passed. A boolean flag that was not used is `undefined`, not `false`. That is why the flags are typed as `true | undefined` rather than `boolean` — Commander sets them to `true` when present and leaves them `undefined` when absent.

---

## 5.6 Interactive vs Non-Interactive Mode

The assistant has two modes. **Non-interactive** (`--print`) reads the question, calls Claude once, prints the answer, and exits — useful in scripts and pipes. **Interactive** opens the terminal UI from Chapter 4 and keeps the session alive.

The detection is straightforward:

```typescript
// src/cli.ts

async function runOnce(
  prompt: string | undefined,
  options: { model?: string; verbose?: true }
) {
  if (!prompt) {
    console.error("Error: --print mode requires a prompt argument.")
    process.exit(1)
  }

  // Import main.ts API call — we built this in Chapter 2
  const { askClaude } = await import("./main.js")
  const response = await askClaude(prompt, options)
  console.log(response)
}

async function runInteractive(options: { model?: string; verbose?: true }) {
  // Import and render the Ink UI from Chapter 4
  const React = await import("react")
  const { render } = await import("ink")
  const { App } = await import("./ui.js")

  await render(
    React.default.createElement(App, {
      model: options.model ?? "claude-opus-4-6",
    })
  )
}
```

The lazy `await import()` pattern from Chapter 2 applies here too — the Ink UI is a heavy dependency. When running in `--print` mode, the UI code is never loaded.

You can also detect whether stdin is a pipe, which means there is no human at the keyboard. When `process.stdin.isTTY` is `false`, the user is probably piping input to the program from a script:

```typescript
// Detect piped input
const isInteractive = process.stdin.isTTY === true

if (!isInteractive && !options.print) {
  // Automatically treat piped input as --print mode
  const chunks: string[] = []
  for await (const chunk of process.stdin) {
    chunks.push(chunk.toString())
  }
  const pipedPrompt = chunks.join("").trim()
  await runOnce(pipedPrompt || prompt, options)
  return
}
```

The Claude Code source does this check in a similar way — `process.stdout.isTTY` determines whether Ink renders to the terminal or to a raw output stream.

---

## 5.7 Early Flag Parsing

Some flags must be read before Commander runs. Settings files, for example, affect how the application initialises — which means you need to know the settings path before you can even set up Commander properly.

The solution is a small helper that scans `process.argv` directly, before Commander sees it. It handles both `--flag value` and `--flag=value` syntax:

```typescript
// src/utils/cliArgs.ts (from the Claude Code source)

export function eagerParseCliFlag(
  flagName: string,
  argv: string[] = process.argv,
): string | undefined {
  for (let i = 0; i < argv.length; i++) {
    const arg = argv[i]

    // --flag=value syntax
    if (arg?.startsWith(`${flagName}=`)) {
      return arg.slice(flagName.length + 1)
    }

    // --flag value syntax
    if (arg === flagName && i + 1 < argv.length) {
      return argv[i + 1]
    }
  }
  return undefined
}
```

Usage before Commander runs:

```typescript
// Read --settings before anything else initialises
const settingsPath = eagerParseCliFlag("--settings")
if (settingsPath) {
  process.env.CLAUDE_SETTINGS_PATH = settingsPath
}

// Now safe to run Commander
await program.parseAsync(process.argv)
```

---

## 5.8 Subcommands

A subcommand is a named mode of operation — `git commit`, `git push`, and `git log` are subcommands of `git`. Our assistant needs a `config` subcommand to set preferences without opening a session:

```typescript
// src/cli.ts

const config = program
  .command("config")
  .description("View and edit assistant configuration")

config
  .command("get <key>")
  .description("Print the value of a config key")
  .action(async (key: string) => {
    const { getConfig } = await import("./config/index.js")
    const value = await getConfig(key)
    console.log(value ?? "(not set)")
  })

config
  .command("set <key> <value>")
  .description("Set a config value")
  .action(async (key: string, value: string) => {
    const { setConfig } = await import("./config/index.js")
    await setConfig(key, value)
    console.log(`Set ${key} = ${value}`)
  })
```

The Claude Code source follows the same pattern for its `mcp` subcommand family — `mcp serve`, `mcp list`, `mcp remove`, each with their own options and action handlers:

```typescript
// src/main.tsx (from the Claude Code source)

const mcp = program.command("mcp")
  .description("Configure and manage MCP servers")

mcp.command("serve")
  .description("Start the Claude Code MCP server")
  .option("-d, --debug", "Enable debug mode", () => true)
  .action(async ({ debug }) => {
    const { mcpServeHandler } = await import("./cli/handlers/mcp.js")
    await mcpServeHandler({ debug })
  })

mcp.command("list")
  .description("List configured MCP servers")
  .action(async () => {
    const { mcpListHandler } = await import("./cli/handlers/mcp.js")
    await mcpListHandler()
  })
```

Each subcommand action lazily imports its handler so the full handler code is only loaded when that subcommand is actually invoked.

---

## 5.9 Exit Codes

A well-behaved CLI communicates success or failure through its exit code. Exit code `0` means success. Any non-zero code means failure. Scripts and CI systems use these codes to decide whether to continue.

```typescript
// Successful completion — exit code 0 (default)
process.exit(0)

// Failure — exit code 1 is the conventional "general error"
process.exit(1)

// Set without exiting immediately — Node will use this when the process ends
process.exitCode = 1
```

The difference between `process.exit(1)` and `process.exitCode = 1` matters in async code. `process.exit()` terminates immediately, which can cut off pending operations like flushing output buffers. Setting `process.exitCode` and letting the process end naturally is safer:

```typescript
async function runOnce(prompt: string, options: Options) {
  try {
    const response = await askClaude(prompt, options)
    console.log(response)
    // process exits naturally with code 0
  } catch (error) {
    console.error("Error:", error instanceof Error ? error.message : String(error))
    process.exitCode = 1
    // process exits naturally with code 1
  }
}
```

---

## 5.10 Putting It Together

Here is the complete `src/cli.ts`:

```typescript
// src/cli.ts

import { Command, Option, InvalidArgumentError } from "@commander-js/extra-typings"
import { eagerParseCliFlag } from "./utils/cliArgs.js"

// ── Early parsing — must run before Commander ──────────────────────────────

const settingsPath = eagerParseCliFlag("--settings")
if (settingsPath) {
  process.env.ASSISTANT_SETTINGS_PATH = settingsPath
}

// ── Program definition ─────────────────────────────────────────────────────

const program = new Command()
  .name("my-assistant")
  .description("A coding assistant — interactive by default, use -p for one-shot use")
  .version("0.1.0", "-v, --version")
  .enablePositionalOptions()
  .argument("[prompt]", "Your question or instruction")
  .option("--verbose",         "Show detailed output",     () => true as const)
  .option("-p, --print",       "Print response and exit",  () => true as const)
  .option("--model <model>",   "Model to use")
  .option("--settings <path>", "Path to settings file")
  .addOption(
    new Option("--output-format <fmt>", "Output format (with --print)")
      .choices(["text", "json"] as const)
      .default("text" as const)
  )

// ── Config subcommand ──────────────────────────────────────────────────────

const config = program
  .command("config")
  .description("View and edit configuration")

config
  .command("get <key>")
  .description("Print a config value")
  .action(async (key: string) => {
    const { getConfig } = await import("./config/index.js")
    console.log((await getConfig(key)) ?? "(not set)")
  })

config
  .command("set <key> <value>")
  .description("Set a config value")
  .action(async (key: string, value: string) => {
    const { setConfig } = await import("./config/index.js")
    await setConfig(key, value)
    console.log(`Set ${key} = ${value}`)
  })

// ── Main action ────────────────────────────────────────────────────────────

program.action(async (prompt, options) => {
  const isPiped      = process.stdin.isTTY !== true
  const isOnceMode   = options.print || isPiped

  if (isOnceMode) {
    // Non-interactive: one question, one answer, exit
    const finalPrompt = prompt ?? (isPiped ? await readStdin() : undefined)

    if (!finalPrompt) {
      console.error("Error: provide a prompt or pipe input to use --print mode.")
      process.exitCode = 1
      return
    }

    try {
      const { askClaude } = await import("./main.js")
      const response = await askClaude(finalPrompt, {
        model:   options.model ?? "claude-opus-4-6",
        verbose: options.verbose === true,
      })
      console.log(response)
    } catch (error) {
      console.error("Error:", error instanceof Error ? error.message : String(error))
      process.exitCode = 1
    }

  } else {
    // Interactive: open the terminal UI
    const React      = await import("react")
    const { render } = await import("ink")
    const { App }    = await import("./ui.js")

    await render(
      React.default.createElement(App, {
        model:         options.model ?? "claude-opus-4-6",
        initialPrompt: prompt,
      })
    )
  }
})

// ── Helpers ────────────────────────────────────────────────────────────────

async function readStdin(): Promise<string> {
  const chunks: Buffer[] = []
  for await (const chunk of process.stdin) {
    chunks.push(Buffer.from(chunk))
  }
  return Buffer.concat(chunks).toString("utf-8").trim()
}

// ── Entry point ────────────────────────────────────────────────────────────

await program.parseAsync(process.argv)
```

Add the binary entry to `package.json` so the command is available after `npm install -g`:

```json
{
  "name": "my-assistant",
  "version": "0.1.0",
  "type": "module",
  "bin": {
    "my-assistant": "./src/cli.ts"
  },
  "scripts": {
    "start": "bun run src/cli.ts",
    "dev":   "bun --watch run src/cli.ts"
  }
}
```

Test both modes:

```bash
# One-shot mode
bun run src/cli.ts --print "What is the capital of France?"

# Interactive UI
bun run src/cli.ts

# Piped input
echo "What is 2 + 2?" | bun run src/cli.ts

# Config subcommand
bun run src/cli.ts config set model claude-opus-4-6
bun run src/cli.ts config get model

# Help (generated automatically)
bun run src/cli.ts --help
```

---

## Chapter Summary

| Concept | What it does |
|---|---|
| `Command` | The root Commander.js object — chain `.option()`, `.argument()`, `.action()` |
| `.option()` | Declares a flag — boolean or value-taking, with optional default |
| `.addOption(new Option())` | Declares a flag with `.choices()` validation or `.argParser()` |
| `InvalidArgumentError` | Throws a well-formatted Commander error from inside `.argParser()` |
| `.argument("[name]")` | Declares an optional positional argument |
| `.action()` | The handler — receives positional args first, then the typed options object |
| `@commander-js/extra-typings` | Makes the options object in `.action()` fully typed |
| `.command()` | Adds a named subcommand with its own flags and action |
| `eagerParseCliFlag` | Reads a specific flag directly from `process.argv` before Commander runs |
| `process.stdin.isTTY` | `false` when stdin is a pipe — use to auto-detect non-interactive mode |
| `process.exitCode` | Sets the exit code without terminating immediately — safer than `process.exit()` |
| `parseAsync` | Parses `process.argv` and calls the matching `.action()` handler |

Next chapter we add keyboard handling to the interactive session — history navigation with arrow keys, multi-line input, and clean Ctrl+C cancellation.
