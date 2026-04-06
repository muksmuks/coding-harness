# Claude Code — Technical Concepts & Design Patterns

## TypeScript Features

- **Generics** and generic type parameters
- **Discriminated unions** (extensively for message types, permission modes, task states)
- **Mapped types** (`[K in keyof T]`)
- **Utility types**: `Partial<T>`, `Omit<T>`, `Pick<T>`, `Record<K,V>`, `Readonly<T>`
- **`satisfies` operator** (TypeScript 4.9+)
- **`as const` assertions** for literal types
- **Conditional types** (`extends` syntax)
- **`keyof` operator**
- **Branded types** (`z.string().brand<...>()`)
- **Strict null checking**

---

## Runtime & Build

- **Bun** (primary runtime, not Node.js)
- Native TypeScript execution (no separate compile step)
- Feature flags via `feature()` from `bun:bundle` for dead code elimination
- Source maps published to npm

---

## React & Terminal UI

- **React** for component composition
- **Ink** (terminal React renderer) — custom fork in `src/ink/`
- 60+ custom React hooks (`useState`, `useReducer`, `useContext`, `useCallback`, `useMemo`, `useRef`, `useLayoutEffect`)
- **Context API** for state management (AppContext, TerminalFocusContext, etc.)
- **Yoga layout library** for terminal layout engine
- Virtual scrolling for large lists
- ANSI color/styling, scrolling, tab navigation, spinners

---

## CLI

- **Commander.js** (`@commander-js/extra-typings`) for argument parsing
- ~50 slash commands with a command registry pattern
- Interactive REPL mode and non-interactive programmatic mode

---

## Data Validation

- **Zod v4** — 1,100+ schemas for tools, configs, API responses, permissions, hooks
- `zodToJsonSchema()` for OpenAPI/MCP integration
- Custom refinements, lazy schemas, semantic coercion

---

## Async & Streaming

- 3,600+ `async`/`await` usages
- **Server-Sent Events (SSE)** for LLM token streaming
- `ReadableStream` / `WritableStream` data pipelines
- **WebSocket** bidirectional streaming
- Worker threads, parallel agent execution (swarm pattern)
- Event emitters for pub/sub

---

## AI / LLM Integration

- **`@anthropic-ai/sdk`** — Claude API client
- Tool use (`ToolUseBlockParam`, `ToolResultBlockParam`)
- Extended thinking / reasoning mode
- Prompt caching, token budget management, cost tracking
- Vision/image understanding
- Message history and context window management

---

## MCP (Model Context Protocol)

- **`@modelcontextprotocol/sdk`**
- MCP server management, lifecycle, connection pooling
- OAuth integration for MCP servers
- Tool elicitation (interactive parameter filling)
- In-process and WebSocket-based MCP transports
- Dynamic tool loading from MCP servers

---

## Permissions & Security

- 6-stage permission enforcement pipeline
- Permission modes: `default`, `acceptEdits`, `bypassPermissions`, `dontAsk`, `plan`, `auto`
- Rule precedence: policy > flag > user > project > local > session
- AI-based classifier for auto-approval
- **Tree-sitter** AST analysis for bash safety
- macOS Keychain integration, OAuth 2.0 credential storage

---

## Search & Text Processing

- **ripgrep** integration for code search
- Glob pattern matching
- Markdown rendering with Claude-specific extensions
- Syntax highlighting, ANSI processing
- `ansiToPng` for image generation from terminal output

---

## IDE & Language Server Integration

- VS Code and JetBrains extension bridges
- Bidirectional IPC transport layer
- **LSP (Language Server Protocol)** client — hover, go-to-definition, completions, diagnostics

---

## Multi-Agent / Swarm

- Coordinator mode for spawning sub-agents
- Parallel task execution with mailbox-pattern inter-agent communication
- Local, remote, and in-process agent types
- Team context and teammate snapshot persistence

---

## Telemetry & Observability

- **OpenTelemetry** + gRPC for usage analytics
- **GrowthBook** for feature flags
- **Datadog** analytics
- Startup profiler (checkpoint-based), Perfetto tracing
- Token/cost tracking per query

---

## Design Patterns

| Pattern | Where Used |
|---|---|
| Command | Slash command system |
| Observer | Event emitters, Context providers |
| State Machine | Task lifecycle, permission states |
| Chain of Responsibility | Permission enforcement pipeline |
| Strategy | Transport layers, permission strategies |
| Adapter | SDK message compatibility layer |
| Factory | Tool/command instantiation |
| Pub/Sub | Memory sync, event system |

---

## Key Third-Party Libraries

- `react`, `ink` — Terminal UI
- `zod` — Validation
- `commander.js` — CLI parsing
- `lodash-es` — Utilities
- `chalk` — Terminal colors
- `opentelemetry/*` — Observability
- `growthbook` — Feature flags
- Various **Protobuf** packages for generated types
