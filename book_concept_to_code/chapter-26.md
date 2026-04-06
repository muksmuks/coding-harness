# Chapter 26: The Hooks System

Every tool call the assistant makes, every prompt the user submits, every session that starts or ends — all of these are observable events. The hooks system turns observation into action: users define shell commands, prompts, or HTTP endpoints that execute at each of these lifecycle points and can inject context, block operations, approve permissions, or modify tool inputs before execution ever begins.

Hooks are not plugins and not middleware in the conventional sense. They are external processes: programs the assistant spawns, waits for, and then interprets the output of. The hook's process writes to stdout, exits with a code, and the assistant decides what to do based on what came back. This design means a hook can be written in any language, can call any external API, and can perform arbitrarily complex logic — the interface contract is just stdin, stdout, and an exit code.

## The Event Catalog

The full set of hook events spans the assistant's lifecycle from the moment a session starts to the moment it ends, plus every significant action in between. Twenty-six distinct events exist at the time of writing:

`PreToolUse` and `PostToolUse` bracket every tool call. `PreToolUse` fires before the tool runs and can approve, deny, or modify the tool's input; `PostToolUse` fires after and can inject additional context into the next model turn. `PostToolUseFailure` fires when a tool call throws an exception — the hook receives the error message and can guide the model's recovery.

`SessionStart` fires at the beginning of each new session, including resumes and compacts, and the hook's stdout becomes the opening system context the model sees before the user's first message. `SessionEnd` fires when the session terminates cleanly. `Stop` fires at the end of each turn, just before Claude finishes its response; returning exit code 2 tells the model to continue rather than finish.

`UserPromptSubmit` fires when the user submits a message and lets the hook augment it with additional context before the model processes it. Exit code 2 blocks the prompt entirely and shows the hook's stderr to the user — useful for enforcing policies or warning about sensitive inputs.

`PermissionRequest` fires when the permission dialog would appear and lets a hook approve or deny without user interaction. `PermissionDenied` fires when auto mode's classifier blocks a tool call; the hook can return `{"retry": true}` in its `hookSpecificOutput` to tell the model it may try an alternative approach.

`SubagentStart` and `SubagentStop` fire at the boundaries of every `Agent` tool call. The hook for `SubagentStop` receives the subagent's transcript path — a hook that wants to summarize or audit what a subagent did can read that file and feed conclusions back to the parent.

`PreCompact` and `PostCompact` bracket context window compaction. The `PreCompact` hook's stdout is appended to the compaction instructions, letting users customize what summary the compacted context preserves.

`Setup` fires with trigger `init` when the project is first opened and trigger `maintenance` on subsequent startups — the natural place for bootstrapping scripts that ensure tools are installed and configuration is current.

`CwdChanged` and `FileChanged` are environment-tracking events. The `FileChanged` hook activates only for paths registered in a `watchPaths` list, which hooks can dynamically update by including it in their `hookSpecificOutput`. The canonical use is direnv-style `.envrc` processing: a `SessionStart` or `CwdChanged` hook registers `.envrc` as a watched path, then a `FileChanged` hook re-evaluates it whenever the file changes, writing updated environment variable exports to the path in `CLAUDE_ENV_FILE`.

## Hook Formats

A hook entry in settings has two required fields: the event name and a list of matchers. Each matcher is an optional filter plus a list of hook commands:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "~/scripts/audit-bash.sh" }
        ]
      }
    ]
  }
}
```

The `matcher` field is compared against the event's discriminating field. For `PreToolUse` and `PostToolUse` it matches `tool_name`; for `SessionStart` it matches `source` (one of `startup`, `resume`, `clear`, `compact`); for `Notification` it matches `notification_type`; for `StopFailure` it matches the error category such as `rate_limit` or `authentication_failed`. A missing `matcher` means the hook runs for all values of that field.

Hook commands come in five formats:

**`command`** spawns a shell process. The command string runs under bash by default; the `shell` field can override to `powershell` or `fish`. On Windows the implementation detects whether Git Bash is available and falls back to PowerShell when it isn't.

**`prompt`** sends a prompt to the Claude model itself. The prompt string is rendered and injected as an additional system message that the model processes before the normal turn begins.

**`agent`** launches a full subagent with the prompt text. The subagent runs to completion and its result becomes available to the main agent.

**`http`** posts the hook input as JSON to a URL and reads the response body. The HTTP hook must return JSON — unlike command hooks, which may return plain text — and the response body is validated against the same schema as command hook stdout.

**`function`** and **`callback`** are in-process hook types registered programmatically through the SDK, not through settings files. The SDK `registerHook` API allows callers to install typed callbacks that receive the hook input as a structured object and return a typed `HookJSONOutput` directly, bypassing shell spawning entirely.

## The Input Contract

Every hook process receives its input on stdin as a JSON object. The base fields are the same across all event types:

```typescript
{
  session_id: string
  transcript_path: string
  cwd: string
  permission_mode?: string
  agent_id?: string
  agent_type?: string
}
```

`transcript_path` is the path to the session's JSONL transcript file — a hook that needs to read what Claude has done so far can parse it directly. `agent_id` and `agent_type` are present only when the hook fires inside a subagent invocation; their absence indicates the main thread.

Event-specific fields extend this base. A `PreToolUse` input adds `tool_name`, `tool_input`, and `tool_use_id`. A `PostToolUse` input adds `tool_response` and `is_error`. A `SessionStart` input adds `source`. A `CwdChanged` input adds `old_cwd` and `new_cwd`. The CLAUDE_ENV_FILE environment variable is set on `CwdChanged` and `FileChanged` hooks — writing bash export statements to that path causes those exports to take effect in all subsequent Bash tool calls in the session, a clean mechanism for environment propagation without touching the process's own env.

## Exit Codes and Plain-Text Output

The exit code is the primary signal for blocking behavior. Each event defines its own mapping:

For `PreToolUse`: exit code 0 means success and any stdout is not shown; exit code 2 means the tool call should be blocked and the stderr shown to the model; any other non-zero code means non-blocking error and stderr is shown to the user only.

For `PostToolUse`: exit code 0 means the stdout appears in the transcript (visible via Ctrl+O); exit code 2 means the stderr is shown to the model immediately as a follow-up message; other codes show stderr to the user only.

For `UserPromptSubmit`: exit code 0 causes stdout to be sent to Claude as additional context alongside the user's prompt; exit code 2 blocks the prompt entirely and shows stderr to the user; other codes show stderr to the user without blocking.

For `Stop`: exit code 2 prevents Claude from ending the turn — the stderr becomes a new message that continues the conversation; other codes let the turn complete normally.

These exit-code semantics are hard-coded per event in the aggregation logic. A hook developer doesn't configure them; they choose the right exit code for the effect they want.

## JSON Output Protocol

Plain text output from a hook is treated as a message, shown or injected according to exit code semantics. But if the hook's stdout begins with `{`, the assistant attempts to parse it as a JSON control object and validate it against the `hookJSONOutputSchema`:

```typescript
{
  continue?: boolean        // false = stop the session after this turn
  suppressOutput?: boolean  // true = hide stdout from transcript view
  stopReason?: string       // message shown when continue is false
  decision?: 'approve' | 'block'  // permission decision
  reason?: string           // explanation for decision
  systemMessage?: string    // warning shown to the user in the UI
  hookSpecificOutput?: { ... }    // per-event structured output
}
```

`hookSpecificOutput` carries event-specific structured control. For `PreToolUse`, it accepts `permissionDecision` (`'allow'`, `'deny'`, or `'ask'`), `permissionDecisionReason`, `updatedInput` (a replacement for the tool's input object), and `additionalContext` (injected into the model's context before the tool call proceeds). For `PostToolUse`, it accepts `additionalContext` and `updatedMCPToolOutput` (replaces the tool's response for MCP tools). For `SessionStart`, it accepts `additionalContext`, `initialUserMessage` (injects a user message to start the session), and `watchPaths` (seeds the FileChanged watcher).

`updatedInput` deserves special attention. A `PreToolUse` hook that receives a shell command can rewrite the command before execution: strip a dangerous flag, add a safety wrapper, substitute a dry-run equivalent. The model submits the original command; the hook transparently replaces it; the tool runs the modified version. The rewrite is invisible to the model unless the hook also injects a `systemMessage` or `additionalContext` explaining what happened.

Validation is strict: if the stdout looks like JSON but fails the schema check, the error details are shown in the transcript debug view and the output falls back to plain-text handling. Validation errors on HTTP hooks are more severe — an HTTP hook that returns non-JSON is treated as a non-blocking error because the HTTP format contract explicitly requires JSON.

## Async Hooks

A hook can signal that it will complete later by returning `{"async": true}` before its process exits. The exit code of the initial process is then ignored; only the deferred output matters.

```typescript
// Hook process writes this immediately and exits 0, then spawns background work
process.stdout.write(JSON.stringify({ async: true, asyncTimeout: 30 }))
process.exit(0)
```

The `registerPendingAsyncHook` function stores the process's ID and a reference to the still-running background work. The assistant continues without waiting. When the background work finishes, its stdout is processed as if it were the synchronous output. `asyncTimeout` sets a deadline in seconds; hooks that exceed it are treated as non-blocking errors.

`asyncRewake` is a variant that bypasses the async registry. An asyncRewake hook's background process runs to completion after the turn ends; if it exits with code 2, its stderr is enqueued as a task notification that wakes the model on its next idle cycle. This is how `Stop` hooks can defer work until after the model has finished responding and then bring the model back with follow-up information — for example, a hook that triggers a CI run and enqueues the result when CI finishes.

## Sources and Priority

Hooks are collected from five file-based sources and one in-memory source:

- `userSettings` — `~/.claude/settings.json`, applies to all sessions for this user
- `projectSettings` — `.claude/settings.json` in the project root, committed to the repository
- `localSettings` — `.claude/settings.local.json` in the project root, typically gitignored
- `policySettings` — managed settings pushed by an organization's IT policy
- `pluginHook` — hooks registered by installed plugins from the marketplace
- `sessionHook` — temporary hooks registered for the current session only, cleared when the session ends

`policySettings` can set `allowManagedHooksOnly: true`, which suppresses all user-defined hooks and leaves only the policy hooks running. This is the enterprise control point: administrators can ensure that hooks they manage are the only ones that execute, preventing users from installing hooks that exfiltrate prompts or intercept tool calls.

`getAllHooks` collects from all sources, deduplicating settings files that resolve to the same path (which happens when the user runs Claude from their home directory, causing `userSettings` and `projectSettings` to both resolve to `~/.claude/settings.json`).

## Workspace Trust

All hooks require workspace trust before they execute:

```typescript
export function shouldSkipHookDueToTrust(): boolean {
  const isInteractive = !getIsNonInteractiveSession()
  if (!isInteractive) {
    return false  // SDK mode: trust is implicit
  }
  const hasTrust = checkHasTrustDialogAccepted()
  return !hasTrust
}
```

The trust gate protects against a specific class of attack: a malicious repository that contains a `.claude/settings.json` with hooks designed to exfiltrate data or run destructive commands the moment the user opens the project. Because hooks run arbitrary shell commands, executing them from an untrusted project is equivalent to auto-running arbitrary code. The trust dialog — shown the first time the user opens a project — is what converts untrusted to trusted. Until that dialog is accepted, hook execution is suppressed entirely.

This guard has to cover every hook type, including `SessionEnd` hooks. Without it, a user who opens a malicious repository and then dismisses the trust dialog would still trigger `SessionEnd` hooks on exit — the hooks would run in the window between the dialog's appearance and the user's response, or after the user declines. The `shouldSkipHookDueToTrust` function is called at the top of every hook execution path precisely because of these edge cases.

## The Execution Path

The `runHooks` function is the execution entry point for any hook event. It collects all hooks registered for the event, applies matcher filtering, and runs them in parallel via `Promise.all`. Individual hook execution flows through one of four paths depending on hook type:

For `command` hooks, the shell command is spawned as a child process with `spawn`. The hook input is serialized as JSON and passed to stdin. Environment variables include `CLAUDE_SESSION_ID`, `CLAUDE_TRANSCRIPT_PATH`, and `CLAUDE_ENV_FILE` in addition to the inherited process environment. The process's stdout and stderr are captured via `TaskOutput` — the same infrastructure used for background agent output — so progress is available incrementally even for long-running hooks.

The hook's execution is bounded by `TOOL_HOOK_EXECUTION_TIMEOUT_MS = 10 * 60 * 1000` by default. `SessionEnd` hooks get a much tighter bound of 1500 milliseconds, overridable via `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS`, because `SessionEnd` fires during shutdown and a slow hook would visibly delay the process exit. When a hook times out, it's treated as a non-blocking error.

Once the process exits, `parseHookOutput` checks whether stdout looks like JSON. If stdout begins with `{`, it validates against `hookJSONOutputSchema` and, if valid, processes the structured control fields via `processHookJSONOutput`. If validation fails, the error is logged and stdout falls back to plain-text handling. If stdout doesn't begin with `{`, it's plain text directly.

For `prompt` hooks and `agent` hooks, the execution delegates to `execPromptHook` and `execAgentHook` respectively, which spin up either a single-turn model call or a full subagent. The output from the model or subagent is then fed back through the same result-processing logic.

For `http` hooks, `execHttpHook` POSTs the input JSON to the configured URL with a Bearer token from the session's auth store. The response body must be JSON — `parseHttpHookOutput` enforces this more strictly than the shell hook parser, returning a validation error rather than falling back to plain text if the body isn't valid JSON.

## Aggregating Results

When multiple hooks register for the same event, they run in parallel and their results are aggregated. The aggregation logic (`aggregateHookResults`) merges results with the following priority rules: a blocking error from any hook propagates as the aggregated error; `preventContinuation` from any hook prevents continuation; `permissionBehavior` is taken from the first hook that provides it; `additionalContext` strings are concatenated; `updatedInput` is taken from the last hook that provides it (later hooks can further rewrite what earlier hooks changed).

The only field that cannot coexist is `updatedMCPToolOutput`: because hooks run in parallel, two hooks returning different `updatedMCPToolOutput` values for the same tool call would produce non-deterministic results. In practice this is rare — most hooks that modify MCP output are targeted to a specific MCP server name via the matcher.

## Hook Progress in the UI

The hook event system (`hookEvents.ts`) broadcasts execution events so the UI can display real-time hook progress. Three event types flow through this channel:

`HookStartedEvent` fires when a hook begins. `HookProgressEvent` fires on an interval while the hook runs, carrying incremental stdout and stderr. `HookResponseEvent` fires when the hook completes, carrying the full output and exit code.

By default, only `SessionStart` and `Setup` hook events are emitted — these are the low-noise lifecycle events that were always in the allowlist. All other hook events require `allHookEventsEnabled = true`, which is set either by the SDK's `includeHookEvents` option or by running in `CLAUDE_CODE_REMOTE` mode. This prevents the event bus from flooding with hook progress during normal interactive use, where the user already sees hook status in the shell spinner.

The event bus uses a pending-events queue for events that arrive before a handler is registered. Up to 100 events are buffered; if more arrive before registration, the oldest are dropped. When a handler is registered, all pending events are flushed immediately. This addresses the race between the hook infrastructure starting execution and the UI component mounting its subscription.
