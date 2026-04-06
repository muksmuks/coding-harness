# Claude Code — Architecture

## Overview

Claude Code is a terminal-based AI coding assistant. Requests flow from user inputs through a command layer into a central engine, which invokes tools, enforces permissions, calls external services, and renders output.

---

## Architecture Layers

### 1. Input Layer

| Component | Description |
|---|---|
| **CLI** (Commander.js / `main.tsx`) | Primary entry point; parses flags and arguments |
| **IDE Extensions** (VS Code / JetBrains) | Connects via the Bridge layer using bidirectional IPC |
| **Voice Input** | Speech-to-text converted to commands |

---

### 2. Bridge Layer

| Component | Description |
|---|---|
| **IDE Bridge** | Bidirectional IPC channel between IDE extensions and the CLI core |

---

### 3. Command Layer

| Component | Description |
|---|---|
| **Slash Commands** (~50) | `/commit`, `/review`, `/memory`, `/config`, `/doctor`, `/tasks`, etc. |
| **Keybindings** | Customizable shortcuts; includes full Vim mode emulation |

---

### 4. Core Engine

> Central orchestration loop — all tool calls, LLM interactions, and state management flow through here.

| Component | Description |
|---|---|
| **QueryEngine** | Main LLM orchestration loop; drives all API calls and tool invocations |
| **Streaming Handler** | SSE-based token buffering for real-time output |
| **Thinking Mode** | Extended reasoning support for complex tasks |
| **Token Counter & Context Manager** | Tracks token usage; manages context window limits |

---

### 5. Tool System (~40 tools)

All tool calls pass through the Permission System before execution.

| Tool | Description |
|---|---|
| **File Tools** | `Read`, `Write`, `Edit`, `Glob` — filesystem operations |
| **Shell Tool** | Bash command execution |
| **Search Tools** | `Grep` / ripgrep for content search |
| **Web Tools** | `WebFetch`, `WebSearch` |
| **Git Tools** | Commit, diff, status, branch operations |
| **Agent Tool** | Spawns sub-agents for parallel work |
| **Notebook Tool** | Jupyter notebook read/edit support |

---

### 6. Permission System

Sits between the engine and every tool call. Implemented across `src/utils/permissions/` and `src/hooks/toolPermission/`.

#### 6.1 Permission Modes

| Mode | Behavior |
|---|---|
| `default` | Always prompt the user interactively |
| `acceptEdits` | Auto-allow safe file edits within the working directory; prompt for everything else |
| `bypassPermissions` | Skip all checks — approve everything (YOLO mode) |
| `dontAsk` | Auto-deny everything |
| `plan` | Step-by-step approval; can be combined with `auto` mode |
| `auto` *(internal)* | AI transcript classifier approves or denies without prompting |

Set via `--permission-mode` CLI flag, `permissions.defaultMode` in `settings.json`, or `CLAUDE_CODE_PERMISSION_MODE` env var. Can also be switched dynamically via SDK control messages.

#### 6.2 Enforcement Pipeline

Every tool call passes through these stages in order:

| Stage | Component | Outcome |
|---|---|---|
| 1 | `tool.checkPermissions()` | Tool-specific logic (path scope, command parsing) |
| 2 | Always-allow rules | Match → approve immediately, skip remaining stages |
| 3 | Always-deny rules | Match → reject immediately |
| 4 | Always-ask rules | Match → force interactive prompt |
| 5 | `PermissionRequest` hooks | User-defined shell scripts that return allow/deny/ask |
| 6 | Classifier *(auto mode only)* | AI evaluates the conversation transcript to decide |
| 7 | Interactive user prompt | User approves, denies, or aborts in the terminal |
| 8 | Mode enforcer | `dontAsk` converts any remaining `ask` → `deny` |

#### 6.3 Permission Rules

Rules are strings like `Bash`, `Bash(npm install)`, `Bash(npm:*)`, `Edit(src/**/*.ts)`, or `Agent(Explore)`. They are stored in three lists per source: `allow`, `deny`, `ask`.

**Rule sources** (highest to lowest priority):

| Source | File | Editable |
|---|---|---|
| `policySettings` | `managed-settings.json` | No (enterprise-managed) |
| `flagSettings` | `--allowed-tools` CLI arg | No |
| `userSettings` | `~/.claude/settings.json` | Yes |
| `projectSettings` | `.claude/settings.json` | Yes (shared via git) |
| `localSettings` | `.claude/local-settings.json` | Yes (gitignored) |
| `session` | Runtime only | Yes (in-memory) |

**Bash pattern matching** (handled inside the Bash tool itself):
- `Bash(npm install)` — exact match
- `Bash(npm:*)` — prefix with word boundary
- `Bash(npm *)` — command + wildcard

#### 6.4 Interactive Prompt

When a decision reaches stage 7, four parallel "races" compete to resolve it:

| Race | Description |
|---|---|
| **Terminal prompt** | User responds directly in the CLI (highest UI priority) |
| **Bridge (CCR)** | Response relayed from the claude.ai web interface |
| **Channel relay** | Response from a mobile or remote client |
| **Background checks** | Hooks and classifier run concurrently while user is deciding |

The first to resolve wins via an atomic `claim()` guard. Starting to type cancels the background classifier (200 ms grace period).

**User choices at the prompt:**
- **Allow once** — temporary, session-only approval
- **Allow always** — persists a new rule to the chosen settings file
- **Deny** — blocks this action (optional feedback)
- **Abort** — cancels the tool call entirely (Esc)

#### 6.5 Hooks (`PermissionRequest` event)

User-defined shell scripts registered under the `PermissionRequest` hook event receive:

```
hook_event_name: "PermissionRequest"
tool_name:       "Bash"
tool_input:      { command: "npm install" }
permission_suggestions: [ ... ]
```

They return `{ behavior: "allow" }` or `{ behavior: "deny", message: "..." }`. Hooks run asynchronously alongside the interactive prompt and race to decide first. In headless/agent contexts (no terminal), hooks are the *only* way to approve a tool call.

#### 6.6 Dangerous Pattern Detection

The classifier and `acceptEdits` fast-path exclude patterns considered too risky for silent approval:

- **Bash** — interpreters (`python`, `node`, `ruby`), package runners (`npm run`, `bunx`), shells (`bash`, `zsh`), eval/exec, network tools (`curl`, `wget`, `ssh`)
- **PowerShell** — `iex`, `Invoke-Expression`, `Start-Process`, `Add-Type`, nested shells
- **Agent** — any Agent allow-rule is flagged dangerous in auto mode

Dangerous rules are stripped when entering auto/plan mode and restored on exit.

#### 6.7 Persistence

```json
// .claude/settings.json (example)
{
  "permissions": {
    "allow": ["Bash(npm install)", "Edit(src/**)"],
    "deny":  ["Bash(rm -rf /)"],
    "ask":   ["Write"],
    "defaultMode": "default",
    "additionalDirectories": ["/data/project"]
  }
}
```

"Allow once" decisions are session-only and never written to disk. Classifier approvals are cached in-memory per `toolUseID`. Enterprise `policySettings` are read-only and can block users from adding their own rules entirely.

---

### 7. Multi-Agent Layer

Activated when the Agent tool is invoked.

| Component | Description |
|---|---|
| **Coordinator** | Orchestrates swarms of sub-agents for parallel tasks |
| **Sub-Agents** | Independent parallel workers; each runs its own QueryEngine loop |
| **Skills System** | Reusable user-defined workflows (e.g., `/commit`, `/review`) |

---

### 8. Service Layer

External integrations called by the engine.

| Service | Description |
|---|---|
| **Anthropic API** | LLM backend (`claude-*` models) |
| **MCP Servers** | Model Context Protocol — pluggable tool/context providers |
| **LSP Client** | Language Server Protocol for code intelligence |
| **OAuth 2.0** | Authentication; credentials stored in macOS Keychain |
| **Feature Flags** | GrowthBook — runtime feature toggling |
| **Telemetry** | OpenTelemetry + gRPC for usage analytics |

---

### 9. State & Persistence

| Store | Description |
|---|---|
| **Conversation State** | In-session message history |
| **Memory (memdir)** | Persistent cross-session memory files |
| **Tasks** | In-session task tracking (TodoWrite) |
| **Config + Migrations** | `settings.json` with versioned schema migrations |

---

### 10. Output Layer

| Component | Description |
|---|---|
| **Terminal UI** | React + Ink — React renderer for terminal interfaces |
| **Remote Sessions** | Cloud-hosted session support |

---

## Data Flow

```
User Input (CLI / IDE / Voice)
        │
        ▼
   Bridge Layer  ◄──── IDE Extensions
        │
        ▼
  Command Layer  (slash commands, keybindings)
        │
        ▼
  ┌─────────────────────────────────┐
  │         QueryEngine             │  ◄──► State & Persistence
  │  (streaming / thinking / tokens)│       (memory, tasks, config)
  └─────────────────────────────────┘
        │                │
        ▼                ▼
   Tool System      Service Layer
  (40+ tools)      (API, MCP, LSP,
        │           OAuth, telemetry)
        │
        ▼
  Permission System
  (check → approve/deny → hooks)
        │
        ▼
  Multi-Agent Layer  (if Agent tool invoked)
  (coordinator → sub-agents → skills)
        │
        ▼
   Output Layer
  (Terminal UI / Remote Sessions)
```

---

## Technology Stack

| Category | Technology |
|---|---|
| Runtime | Bun |
| Language | TypeScript (strict) |
| Terminal UI | React + Ink |
| CLI Parsing | Commander.js |
| Validation | Zod v4 |
| Code Search | ripgrep |
| Protocols | MCP, LSP |
| API Client | Anthropic SDK |
| Auth | OAuth 2.0, macOS Keychain |
| Telemetry | OpenTelemetry + gRPC |
| Feature Flags | GrowthBook |
