# Building a Coding Assistant — Concept to Code
### Master the architecture of Claude Code by building it yourself

> **How this book works:**
> - The original 10-part structure is preserved — each part covers a distinct technical domain
> - Every chapter ends with **working code** you can run immediately
> - Concepts are introduced with **Intuition → Facts → Code** so you always understand *why* before *how*
> - The project grows chapter by chapter into a fully working coding assistant
> - Assumes basic TypeScript knowledge; new language features are explained as they appear

---

## The Project We Are Building

```
my-assistant/
├── src/
│   ├── main.ts              ← entry point            [Ch 2]
│   ├── cli.tsx              ← CLI + terminal UI       [Ch 5, 6]
│   ├── QueryEngine.ts       ← conversation engine     [Ch 8]
│   ├── query.ts             ← agentic loop            [Ch 8]
│   ├── tools.ts             ← tool registry           [Ch 9]
│   ├── Tool.ts              ← tool interface          [Ch 9]
│   ├── state.ts             ← central app state       [Ch 26]
│   ├── history.ts           ← message history         [Ch 26]
│   ├── permissions.ts       ← permission pipeline     [Ch 18]
│   ├── memory/              ← persistent memory       [Ch 27]
│   ├── config/              ← settings + migration    [Ch 28]
│   └── tools/
│       ├── BashTool.ts      ← shell execution         [Ch 13]
│       ├── FileReadTool.ts  ← read files              [Ch 12]
│       ├── FileEditTool.ts  ← write/edit files        [Ch 12]
│       ├── GlobTool.ts      ← file pattern search     [Ch 14]
│       ├── GrepTool.ts      ← code search             [Ch 14]
│       ├── WebFetchTool.ts  ← fetch URLs              [Ch 16]
│       └── AgentTool.ts     ← spawn sub-agents        [Ch 24]
└── package.json
```

---

## Part I — Foundations
*Goal: understand the whole system and get a working skeleton running.*

**Chapter 1 — Anatomy of a Coding Assistant**

> *What you will build:* the project skeleton — `package.json`, `tsconfig.json`,
> and a `src/main.ts` that confirms every dependency is installed.

A plain-English tour of the finished assistant and its five layers.
How layers communicate through async generators. The difference between a chatbot
and an agentic loop. TypeScript concepts used throughout the book.
Project setup with Bun. Your first `bun run src/main.ts`.

*End of chapter:* `bun run src/main.ts` prints "Assistant ready." with no errors.

---

**Chapter 2 — Project Setup with Bun and TypeScript**

> *What you will build:* a script that sends one hardcoded message to Claude
> and prints the response — the simplest possible proof that the SDK works.

Why Bun instead of Node.js. Native TypeScript execution. `strict` mode and why
it catches bugs early. Feature flags via `bun:bundle` for dead code elimination.
Lazy imports for fast startup. The `package.json` scripts that every chapter uses.

*End of chapter:* `bun run src/main.ts "hello"` prints Claude's reply.

---

**Chapter 3 — Designing Your Type System**

> *What you will build:* the shared type definitions file (`src/types.ts`) that
> every later module imports from — Message, Tool, Config, and AppState shapes.

Discriminated unions for state. Branded types for safety (`UserId`, `ToolName`).
The `satisfies` operator. `as const` for literal types. `DeepImmutable<T>` for
preventing accidental mutation. Building a self-documenting codebase through types.

*End of chapter:* `src/types.ts` compiles with zero errors under strict mode and
exports the core types used in every subsequent chapter.

---

## Part II — The User Interface
*Goal: a real CLI with a polished terminal UI that streams output.*

**Chapter 4 — Terminal UI with React and Ink**

> *What you will build:* a minimal Ink app that renders a spinner and a text
> area — the visual shell the assistant will live inside.

Why terminal UIs need a layout engine. What React has to do with a CLI tool.
The Yoga layout library. Building your first Ink component. ANSI colors and styling.
Rendering streaming text, spinners, tab navigation, and status lines.

*End of chapter:* `bun run src/cli.tsx` renders an animated spinner in the terminal.

---

**Chapter 5 — Building the CLI Layer**

> *What you will build:* `src/cli.ts` — a proper CLI that accepts a prompt
> as an argument or enters an interactive REPL when called with no arguments.

Commander.js and `@commander-js/extra-typings`. Defining flags (`--model`,
`--verbose`), positional arguments, and subcommands. Interactive vs.
non-interactive mode. Exit codes and error reporting. REPL input loop.

*End of chapter:* `my-assistant "explain this file"` and `my-assistant` (REPL) both work.

---

**Chapter 6 — Input, Focus, and Keyboard Handling**

> *What you will build:* keyboard input capture, Ctrl+C cancellation,
> command history (up/down arrows), and multi-line input support.

Capturing keystrokes in Ink. Managing focus between UI components.
Buffered input for low-latency feel. Command history with arrow keys.
Handling Ctrl+C cleanly with `AbortController`.

*End of chapter:* the REPL supports history, multi-line input, and clean exit.

---

## Part III — Connecting to the LLM
*Goal: talk to Claude and stream responses back to the terminal.*

**Chapter 7 — Integrating the Anthropic SDK**

> *What you will build:* `src/api.ts` — a thin wrapper around the Anthropic SDK
> with error handling, retry logic, and model selection.

The `@anthropic-ai/sdk` package. Authentication with `ANTHROPIC_API_KEY`.
The `messages.create()` call. Handling API errors gracefully. Model selection
and the `ModelSetting` type. Token counting and the context window.

*End of chapter:* `src/api.ts` sends a message to Claude and returns the response.

---

**Chapter 8 — Streaming Responses Token by Token**

> *What you will build:* replace the blocking API call with a streaming version
> that prints each token to the terminal as it arrives.

Why streaming matters for UX. `async function*` — async generators explained
from scratch. `ReadableStream` and `WritableStream`. Server-Sent Events (SSE).
Token buffering and the `stream_request_start` / `stream_request_end` events.

*End of chapter:* responses stream word-by-word to the terminal in real time.

---

**Chapter 9 — Tool Use and Function Calling**

> *What you will build:* `src/QueryEngine.ts` and `src/query.ts` — the agentic
> loop that detects tool call requests and dispatches them.

What `tool_use` and `tool_result` content blocks look like. The `while(true)`
loop that keeps the conversation going. `stop_reason: "end_turn"` vs.
`stop_reason: "tool_use"`. Building the `QueryEngine` class. Passing tool
schemas to the API.

*End of chapter:* the assistant detects tool calls and echoes back a placeholder result.

---

**Chapter 10 — Extended Thinking and Reasoning Mode**

> *What you will build:* a `--think` flag that enables extended reasoning and
> displays the thinking blocks in a collapsible section of the terminal UI.

What extended thinking is and when to use it. The `thinking` content block.
Rendering thinking blocks separately from the answer. Managing the thinking
token budget. When *not* to use extended thinking.

*End of chapter:* `my-assistant --think "design a caching strategy"` shows reasoning steps.

---

**Chapter 11 — Prompt Caching and Cost Control**

> *What you will build:* a cost tracker (`src/cost.ts`) that logs token usage
> and USD cost after every turn, and a prompt cache configuration.

How prompt caching works. Which parts of the prompt to cache. Token counting
with the SDK. Cost-per-token by model. Building a `CostTracker` class.
Designing prompts for maximum cache reuse.

*End of chapter:* every turn prints `Tokens: 1,200 | Cost: $0.0018` at the bottom.

---

## Part IV — Tools and Capabilities
*Goal: give the assistant real hands — it can now read, write, search, and run code.*

**Chapter 12 — File System Tools**

> *What you will build:* `FileReadTool` and `FileEditTool` — the two most
> commonly used tools in any coding assistant.

Safe path resolution (preventing path traversal). Async file reads with `fs/promises`.
Streaming large files. The string-replacement edit pattern. Writing new files.
File state caching to avoid redundant reads. History snapshots for undo.

*End of chapter:* the assistant can read any file and apply targeted edits.

---

**Chapter 13 — Shell Execution**

> *What you will build:* `BashTool` — a tool that spawns a child process,
> streams stdout and stderr, and enforces a configurable timeout.

`child_process.spawn` vs. `exec`. Streaming stdout/stderr in real time.
Timeouts and process killing. Why bash needs special safety handling.
Tree-sitter AST analysis for detecting dangerous patterns. PowerShell support on Windows.

*End of chapter:* the assistant can run shell commands and see their output.

---

**Chapter 14 — Code Search with ripgrep and Glob**

> *What you will build:* `GrepTool` and `GlobTool` — fast code search and
> file pattern matching backed by ripgrep.

Why `grep` is too slow for large codebases. Wrapping the `rg` binary.
Regex pattern matching, file type filters, context lines. Glob patterns explained.
Returning structured results the model can reason over.

*End of chapter:* the assistant can find files by name and search code by pattern.

---

**Chapter 15 — Git Integration**

> *What you will build:* a `GitTool` with `commit`, `diff`, `status`, and
> `branch` subcommands.

Running git as a child process. Parsing diff output. Commit message generation.
Branch operations. PR creation via the GitHub API. Adding `Co-Authored-By` attribution.

*End of chapter:* `my-assistant "commit my changes with a good message"` works end to end.

---

**Chapter 16 — Web Tools**

> *What you will build:* `WebFetchTool` — fetches a URL and returns its
> content as Markdown so the model can read web pages.

The `fetch` API. HTML-to-Markdown conversion. Handling redirects and errors.
Respecting `robots.txt`. A `WebSearchTool` that queries a search API.
Safe URL handling — never generating URLs, only following user-provided ones.

*End of chapter:* the assistant can fetch and summarize any web page you give it.

---

## Part V — Validation and Safety
*Goal: the assistant never crashes on bad input and never acts without permission.*

**Chapter 17 — Schema-Driven Development with Zod**

> *What you will build:* replace all manual input validation in your tools
> with Zod schemas — every tool input is now validated at runtime.

Zod from scratch: `z.object()`, `z.string()`, `z.number()`, `z.enum()`.
`safeParse` vs. `parse`. Custom refinements. Lazy schemas for recursive types.
`zodToJsonSchema()` for generating the JSON schemas the API expects.
Branded types with `z.string().brand<"FilePath">()`.

*End of chapter:* all tools validate inputs. Invalid model output produces helpful errors.

---

**Chapter 18 — The Permission System**

> *What you will build:* `src/permissions.ts` — a six-stage pipeline that
> checks every tool call before it runs.

Why permissions cannot be an afterthought. The `allow / deny / ask` result type.
Rule precedence: policy → flag → user → project → local → session.
Building the permission pipeline. Interactive prompts. Reading rules from config.
AI-based classifier for auto-approval of low-risk actions.

*End of chapter:* dangerous tool calls prompt the user; safe ones run automatically.

---

**Chapter 19 — Security Patterns**

> *What you will build:* safe shell command validation using Tree-sitter,
> a secret scanner, and OS keychain integration for API key storage.

OWASP top 10 in the context of a coding assistant. Command injection prevention.
Path traversal defence. Preventing secret leakage in tool results.
macOS Keychain / Windows Credential Store integration. OAuth 2.0 credential storage.

*End of chapter:* the assistant refuses to run known-dangerous shell patterns.

---

## Part VI — Extensibility
*Goal: other systems can add tools, and users can write their own skills.*

**Chapter 20 — MCP: Loading Tools from External Servers**

> *What you will build:* an MCP client that connects to a local MCP server
> and appends its tools to your tool registry at startup.

What MCP is and why it exists. The `@modelcontextprotocol/sdk` package.
Server lifecycle management. Tool discovery. OAuth for MCP servers.
In-process vs. WebSocket transports. Tool elicitation (interactive parameter filling).

*End of chapter:* any MCP-compatible tool server's tools appear in your assistant.

---

**Chapter 21 — Plugin Architecture**

> *What you will build:* a plugin loader that reads a `plugins/` directory
> and registers each plugin's commands and tools at startup.

Plugin registry pattern. Plugin validation with Zod. The hook system.
Dynamic module loading. Hot reload in development.
Plugin commands, plugin tools, plugin output styles.

*End of chapter:* a sample plugin adds a `/word-count` command without touching core code.

---

**Chapter 22 — The Skills System**

> *What you will build:* a `/commit` skill — a reusable prompt template that
> runs a multi-step workflow when invoked as a slash command.

What makes a skill different from a tool. Skill file format (Markdown with frontmatter).
Loading skills from disk. Executing a skill inside the query engine.
Skill parameters and validation. Building `/commit`, `/review`, and `/debug`.

*End of chapter:* `/commit` runs a full git commit workflow with one command.

---

## Part VII — Multi-Agent Systems
*Goal: the assistant can spawn and coordinate other agents in parallel.*

**Chapter 23 — Agent Fundamentals**

> *What you will build:* an `AgentTool` — a tool that launches a sub-agent,
> waits for its result, and returns it to the parent.

What makes an agent different from a single LLM call. The `AgentTool` definition.
Passing a task description and tool subset to a sub-agent. Collecting the result.
Agent isolation: why sub-agents should not share state directly.

*End of chapter:* the assistant can delegate a subtask to a focused sub-agent.

---

**Chapter 24 — Spawning and Coordinating Sub-Agents**

> *What you will build:* a coordinator mode that breaks a large task into
> subtasks, spawns parallel agents, and merges their results.

Coordinator vs. worker pattern. The mailbox pattern for inter-agent communication.
Permission synchronization across agents. Parallel task execution with `Promise.all`.
Team context and teammate snapshot persistence.

*End of chapter:* `my-assistant --coordinator "refactor all utils files"` runs agents in parallel.

---

**Chapter 25 — Remote Agents and Cloud Execution**

> *What you will build:* a remote agent runner that executes an agent in the
> cloud over WebSocket and streams results back to the local terminal.

Remote agent types. WebSocket transport. Session isolation. The CCR (Claude Code Remote) architecture.
Reconnection and error recovery. Streaming partial results from a remote agent.

*End of chapter:* an agent runs remotely and its output appears locally in real time.

---

## Part VIII — State, Memory, and Context
*Goal: the assistant remembers everything — within a session and across sessions.*

**Chapter 26 — Managing Conversation State**

> *What you will build:* `src/state.ts` — a `DeepImmutable` `AppState` type
> and a functional update store that every module reads and writes through.

Why scattered variables break down. The immutable state pattern in TypeScript.
`DeepImmutable<T>` explained line by line. Functional updates: `setState(prev => ...)`.
`ToolUseContext` as the per-turn state carrier. Session-level bootstrap state.

*End of chapter:* all session state is in one place, updated immutably, with no shared globals.

---

**Chapter 27 — Persistent Memory**

> *What you will build:* a `memory/` directory system that saves and loads
> typed memory files across sessions.

The `memdir` pattern. Memory types: user, project, feedback, reference.
Reading memories at startup. Writing memories mid-session. The `MEMORY.md` index.
Avoiding stale memories: checking file existence before citing a path.

*End of chapter:* `my-assistant "remember that I prefer tabs over spaces"` persists across restarts.

---

**Chapter 28 — Configuration Management**

> *What you will build:* a settings system with versioned JSON files,
> a migration runner, and environment variable overrides.

Settings file structure. Schema validation with Zod. Version migrations.
Merging user-level, project-level, and flag-level config with clear precedence.
MDM / enterprise policy overrides. Dynamic config reloading.

*End of chapter:* users configure the assistant via `.assistant/settings.json`
without changing code.

---

## Part IX — IDE and Language Server Integration
*Goal: the assistant works inside VS Code and JetBrains, not just the terminal.*

**Chapter 29 — Bridging to VS Code and JetBrains**

> *What you will build:* a `bridge` transport that lets an IDE extension
> send prompts to the running assistant and receive streamed responses.

How IDE extensions communicate with external processes. Bidirectional IPC.
The bridge protocol: request/response + streaming events.
Exposing assistant actions as IDE commands. Handling IDE focus and selection context.

*End of chapter:* a minimal VS Code extension can trigger the assistant and show results.

---

**Chapter 30 — LSP Client Integration**

> *What you will build:* an LSP client that fetches hover info, diagnostics,
> and go-to-definition results and injects them into the assistant's context.

The Language Server Protocol explained. LSP client setup.
Hover, go-to-definition, completions, and diagnostics.
Feeding LSP data as context to the model so it understands the codebase better.
File watcher integration.

*End of chapter:* the assistant knows the type of every symbol it touches.

---

## Part X — Production and Observability
*Goal: the assistant is robust, measurable, and ready to ship.*

**Chapter 31 — Telemetry with OpenTelemetry**

> *What you will build:* structured spans around every API call and tool
> execution, exported to a local collector you can query.

OpenTelemetry basics: spans, traces, exporters. Wrapping API calls and tool calls
in spans. Cost and token tracking per query. Exporting to Datadog or BigQuery.
The Perfetto tracing format for performance analysis. Not impacting latency.

*End of chapter:* every query produces a trace you can inspect to see exactly what happened.

---

**Chapter 32 — Feature Flags with GrowthBook**

> *What you will build:* a `flags.ts` module that reads GrowthBook feature
> flags and gates experimental features behind them.

What feature flags are for. GrowthBook SDK setup. Environment-based overrides.
A/B testing prompts. Rolling out new tools gradually.
Build-time dead code elimination with `bun:bundle` `feature()`.

*End of chapter:* new features can be toggled on/off without a code change or redeploy.

---

**Chapter 33 — Performance Optimization**

> *What you will build:* a startup profiler that checkpoints each init phase
> and reports where time is spent on cold start.

Startup profiling with `performance.now()`. Lazy module loading.
Virtual scrolling for large terminal outputs. Prompt cache reuse patterns.
Parallel prefetch operations. Debouncing and throttling in the UI.

*End of chapter:* cold start time drops by measuring and eliminating slow init paths.

---

**Chapter 34 — Packaging and Distribution**

> *What you will build:* a production-ready npm package with a binary entry
> point, cross-platform shell support, and a publish script.

Building with Bun. The `bin` field in `package.json`. Cross-platform shell detection.
Source maps in the npm distribution. Versioning strategy (semver).
`npm publish` and the release checklist.

*End of chapter:* `npm install -g my-assistant` works on macOS, Linux, and Windows.

---

## Appendices

- **A** — Complete final source code listing (all files, all chapters)
- **B** — TypeScript concepts used in this book (quick reference)
- **C** — Anthropic API message format reference
- **D** — Zod schema patterns cheat sheet
- **E** — MCP protocol specification summary
- **F** — Permission rule configuration reference
- **G** — Building your first end-to-end tool (step-by-step walkthrough)
