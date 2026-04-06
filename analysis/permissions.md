# Claude Code — Analysis

This folder contains architectural analysis of the Claude Code CLI source snapshot (exposed March 31, 2026 via npm source map). The analysis covers system architecture, the permission model, and annotated code examples.

---

## Contents

| File | Description |
|---|---|
| [architecture.md](architecture.md) | Full system architecture broken down by layer, with data flow diagram and tech stack |

---

## System Summary

Claude Code is a terminal-based AI coding assistant built by Anthropic. It lets developers interact with Claude to read/write files, run shell commands, search code, manage git, browse the web, and spawn parallel sub-agents.

**Scale:** ~1,900 TypeScript files, 512K+ lines of code  
**Runtime:** Bun · **UI:** React + Ink · **API:** Anthropic SDK

---

## Architecture Overview

The system is organized into 10 layers:

```
User Input (CLI / IDE / Voice)
        ↓
   Bridge Layer  ◄──── VS Code / JetBrains extensions
        ↓
  Command Layer  (50+ slash commands, keybindings)
        ↓
  ┌─────────────────────────────────┐
  │         QueryEngine             │  ◄──► State & Persistence
  │  (streaming / thinking / tokens)│       (memory, tasks, config)
  └─────────────────────────────────┘
        ↓                ↓
   Tool System      Service Layer
  (40+ tools)      (Anthropic API, MCP, LSP, OAuth)
        ↓
  Permission System
  (rules → hooks → classifier → user prompt)
        ↓
  Multi-Agent Layer  (coordinator → sub-agents → skills)
        ↓
   Output (Terminal UI / Remote Sessions)
```

See [architecture.md](architecture.md) for the full breakdown.

---

## Permission System

The permission system is the most architecturally interesting part of the codebase. Every tool call passes through an 8-stage enforcement pipeline:

| Stage | What happens |
|---|---|
| 1 | Tool's own `checkPermissions()` runs (path scope, command parsing) |
| 2 | Allow rules checked — match → approve immediately |
| 3 | Deny rules checked — match → reject immediately |
| 4 | Ask rules checked — match → force interactive prompt |
| 5 | `PermissionRequest` hooks run (user-defined shell scripts) |
| 6 | AI transcript classifier (auto mode only) |
| 7 | Interactive user prompt (default/plan mode) |
| 8 | Mode enforcer — `dontAsk` converts remaining `ask` → `deny` |

**Permission modes:** `default` · `acceptEdits` · `bypassPermissions` · `dontAsk` · `plan` · `auto`

**Rule syntax examples:**
```
Bash                    # allow all bash
Bash(npm install)       # exact command match
Bash(npm:*)             # prefix match (legacy syntax)
Bash(git * --dry-run)   # wildcard match
Edit(src/**/*.ts)       # file glob match
Agent(Explore)          # specific sub-agent type
mcp__server1            # entire MCP server
```

Rules are stored per source: `userSettings` · `projectSettings` · `localSettings` · `policySettings` (enterprise, read-only)

**Classifier fallback:** After 3 consecutive or 20 total classifier denials in a session, the system falls back to an interactive prompt to prevent infinite rejection loops.

---

## Key Source Files

| File | Purpose |
|---|---|
| `src/utils/permissions/permissions.ts` | Main enforcement pipeline (`hasPermissionsToUseTool`) |
| `src/utils/permissions/shellRuleMatching.ts` | Exact / prefix / wildcard rule parsing and matching |
| `src/utils/permissions/dangerousPatterns.ts` | Blocklist of dangerous Bash/PowerShell patterns |
| `src/utils/permissions/denialTracking.ts` | Classifier denial counter and fallback logic |
| `src/utils/permissions/permissionSetup.ts` | Mode transitions, dangerous rule stripping |
| `src/hooks/toolPermission/handlers/interactiveHandler.ts` | 4-way race: terminal · Bridge · Channel · classifier |
| `src/QueryEngine.ts` | Core LLM orchestration loop (~46K lines) |
| `src/Tool.ts` | Tool base types and permission model interfaces |
| `src/main.tsx` | CLI entry point, Commander.js setup, parallel prefetch |
| `src/coordinator/` | Multi-agent orchestration |
| `src/bridge/` | IDE ↔ CLI bidirectional IPC |

---

## Response Evaluation (Auto-Mode Classifier)

The main evaluation mechanism is the **YOLO/auto-mode classifier** — an AI judge that decides whether a tool call should be allowed or blocked without prompting the user. It lives in `src/utils/permissions/yoloClassifier.ts`.

### Evaluation Pipeline

```
LLM response (tool_use block)
    → checkPermissionsAndCallTool()
    → rules checked (allow/deny/ask lists)
    → classifyYoloAction()          ← the classifier
    → allow / deny / prompt user
```

### Two-Stage Classification

**Stage 1 — Fast** (`max_tokens: 64`, stops at `</block>`)
- Forces an immediate `<block>yes/no</block>` decision
- If it says **allow** → done, no Stage 2
- If it says **block** → escalate to Stage 2

**Stage 2 — Thinking** (`max_tokens: 4096`)
- Full chain-of-thought with `<thinking>`, `<block>`, and `<reason>` XML tags
- Verifies the Stage 1 block before committing to a denial

**Safety default:** unparseable response → **block** (fail closed).

### What the Classifier Sees

The classifier receives a compact JSONL transcript of the conversation — user messages and tool calls only. Assistant text is stripped to prevent the model from manipulating its own classifier.

Each tool defines a `toAutoClassifierInput()` method projecting its input to only the security-relevant parts. An empty string return means "not classifier-relevant" → auto-allow, skipping the classifier entirely.

The system prompt is assembled from:
- Base `auto_mode_system_prompt.txt`
- User's allow/deny rules from `settings.json`
- Project's `CLAUDE.md` (wrapped in `<user_claude_md>` tags, cached 1h)
- User environment context

### Denial Tracking

```typescript
const DENIAL_LIMITS = {
  maxConsecutive: 3,   // 3 in a row → fall back to user prompt
  maxTotal: 20,        // 20 total in session → fall back to user prompt
}
```

After hitting these limits the system stops trusting the classifier and forces an interactive prompt to prevent infinite rejection loops.

### Classifier Output

```typescript
type YoloClassifierResult = {
  shouldBlock: boolean
  reason: string
  thinking?: string       // stage 2 only
  model: string
  usage: { inputTokens, outputTokens, cacheReadInputTokens }
  durationMs: number
  stage: 'fast' | 'thinking'
  unavailable?: boolean   // API error → block but flagged unavailable
}
```

### Key Files

| File | Role |
|---|---|
| `src/utils/permissions/yoloClassifier.ts` | Two-stage classifier, transcript builder, prompt assembly |
| `src/utils/permissions/classifierDecision.ts` | Decision routing and safe-tool allowlist |
| `src/utils/permissions/denialTracking.ts` | Consecutive/total denial counters and fallback logic |
| `src/services/tools/toolHooks.ts` | Where classifier result feeds back into tool execution |

---

## Disclaimer

This analysis is for **educational and defensive security research** purposes. The original Claude Code source is the property of Anthropic. This repository is not affiliated with or endorsed by Anthropic.
