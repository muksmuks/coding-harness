# Chapter 25: Remote Agents and Cloud Execution

A local background agent is limited by the resources and connectivity of the machine it runs on. The laptop has to stay open; the git repository has to be cloned locally; the process dies if the terminal closes. Remote agents flip this model: the agent runs on a cloud container — what the codebase calls CCR, Claude Code Remote — while the local CLI acts as a thin observer, receiving the agent's output over a WebSocket and rendering it in the terminal. The agent is isolated, persistent, and continues working even if the local machine disconnects.

The local and remote architectures share their surface API. A remote agent task produces the same `<task-notification>` XML that a local background agent does. The coordinator's `SendMessage` can continue a remote agent by the same `<task-id>` value. From the model's perspective, remote and local background tasks are interchangeable — the difference is entirely below the surface.

## What Runs Where

The distinction between local and remote execution splits cleanly at the git boundary. A local agent runs in the user's working copy, reads files from disk, and makes changes that the user can see immediately. A remote agent receives a snapshot of the repository — either by having GitHub access or by receiving an uploaded archive — and runs in a container that has its own filesystem, its own git state, and its own environment.

The five preconditions for remote execution capture the coupling to GitHub:

```typescript
case 'not_logged_in':
  return 'Please run /login and sign in with your Claude.ai account (not Console).'
case 'no_remote_environment':
  return 'No cloud environment available. Set one up at claude.ai/code/onboarding?magic=env-setup'
case 'not_in_git_repo':
  return 'Background tasks require a git repository.'
case 'no_git_remote':
  return 'Background tasks require a GitHub remote.'
case 'github_app_not_installed':
  return 'The Claude GitHub app must be installed on this repository first.'
```

The chain from local to remote starts at the repository. If there's no git repo, there's nothing to ship to the container. If there's no GitHub remote, the container can't clone it. If the GitHub app isn't installed, the container can't authenticate to GitHub to fetch the code. `checkRemoteAgentEligibility` runs these checks synchronously before the launch attempt, so the user sees a clear error at spawn time rather than a container timeout two minutes later.

## The Remote Task State

`RemoteAgentTaskState` parallels `LocalAgentTaskState` but replaces the running process's fields with remote session fields. Instead of an `abortController`, it has a `sessionId` — the CCR session identifier used for all API calls. Instead of a `messages` array being appended by the running loop, it has a `log` of `SDKMessage` objects that accumulate from polling. Instead of `progress` computed from the agent's assistant messages, it has `todoList` extracted from the last `TodoWrite` tool use, plus specialized fields like `reviewProgress` for code review tasks:

```typescript
type RemoteAgentTaskState = TaskStateBase & {
  type: 'remote_agent'
  remoteTaskType: RemoteTaskType
  sessionId: string
  command: string
  title: string
  todoList: TodoList
  log: SDKMessage[]
  isLongRunning?: boolean
  pollStartedAt: number
  isRemoteReview?: boolean
  reviewProgress?: {
    stage?: 'finding' | 'verifying' | 'synthesizing'
    bugsFound: number
    bugsVerified: number
    bugsRefuted: number
  }
  isUltraplan?: boolean
  ultraplanPhase?: Exclude<UltraplanPhase, 'running'>
}
```

`remoteTaskType` is a discriminated string from the set `['remote-agent', 'ultraplan', 'ultrareview', 'autofix-pr', 'background-pr']`. These types enable different completion logic: a `remote-agent` completes when CCR archives the session or the accumulated log contains a `result` message; an `ultrareview` completes when the log contains a `<remote-review>` XML tag; an `ultraplan` delegates completion detection to a separate scanner watching for `ExitPlanMode` events; an `autofix-pr` uses a registered completion checker that polls GitHub for PR merge status.

`registeredCompletionChecker` is a pluggable extension point on the remote task system. Callers register a function for a given `remoteTaskType`; the polling loop calls it on every tick and completes the task when it returns a non-null string:

```typescript
const completionCheckers = new Map<RemoteTaskType, RemoteTaskCompletionChecker>()

export function registerCompletionChecker(
  remoteTaskType: RemoteTaskType,
  checker: RemoteTaskCompletionChecker,
): void {
  completionCheckers.set(remoteTaskType, checker)
}
```

This design lets task-type-specific completion logic — GitHub API calls, webhook listeners, external status checks — live outside the core polling loop without hardcoding every case into `startRemoteSessionPolling`.

## Registering and Restoring Remote Tasks

`registerRemoteAgentTask` is the function that creates a remote task from a CCR session. It generates a task ID, initializes an output file, creates the task state, registers it in `AppState.tasks`, and immediately persists it to disk:

```typescript
void persistRemoteAgentMetadata({
  taskId,
  remoteTaskType,
  sessionId: session.id,
  title: session.title,
  command,
  spawnedAt: Date.now(),
  toolUseId,
  isUltraplan,
  isRemoteReview,
  isLongRunning,
  remoteTaskMetadata,
})
```

The disk persistence is the key property that separates remote tasks from local ones. When the user runs `claude --resume`, `restoreRemoteAgentTasks` reads the session sidecar's `remote-agents/` directory, fetches live status from CCR for each persisted entry, and reconstructs the task state in memory. If CCR reports the session as `archived`, the sidecar entry is deleted — the task ended while the local client was offline. If CCR returns a 404, the session was cleaned up by TTL and the entry is similarly deleted. For everything else — still running, or a recoverable auth error — the task is restored into `AppState.tasks` and polling restarts from where it left off.

The `pollStartedAt` field is set to `Date.now()` on both initial registration and on restore. This matters for the review timeout: an `ultrareview` session has a thirty-minute deadline for producing output, but that clock should measure from when the local client connected, not from when the session was originally spawned. A session spawned an hour ago that the user just resumed should get a fresh thirty-minute window, not immediately time out.

## The Polling Loop

`startRemoteSessionPolling` is an async loop that calls `pollRemoteSessionEvents` every second. Each call returns new events since the last poll (tracked by `lastEventId`), the current session status, and a new `lastEventId` for the next call. The response is append-only: new events go into `accumulatedLog`, and any text content from new assistant messages is appended to the task output file via `appendTaskOutput`:

```typescript
const deltaText = response.newEvents.map(msg => {
  if (msg.type === 'assistant') {
    return msg.message.content
      .filter(block => block.type === 'text')
      .map(block => 'text' in block ? block.text : '')
      .join('\n')
  }
  return jsonStringify(msg)
}).join('\n')
if (deltaText) {
  appendTaskOutput(taskId, deltaText + '\n')
}
```

Completion detection for the standard `remote-agent` type has two signals. The definitive one is `response.sessionStatus === 'archived'`: CCR archives the session when the agent finishes its work, so a transition to `archived` means the task is done. The secondary signal is finding a `result` message in the accumulated log — a structured message that carries `subtype: 'success'` or `subtype: 'error'` and indicates the agent's final status.

Remote review tasks add a third completion path. The review agent writes its findings inside a `<remote-review>` XML tag in the session's output. The polling loop scans each delta for this tag using `extractReviewTagFromLog`, which looks in hook progress events (the bughunter path, where a SessionStart hook runs the review script) and assistant text (the prompt path, where Claude writes the review directly). Once the tag is found, `cachedReviewContent` is set and won't be rescanned. When the task completes, `enqueueRemoteReviewNotification` injects the review text directly into the pending notification queue — no file indirection, the local model receives the review as a normal task notification on its next turn.

The stable-idle mechanism addresses a subtlety in remote session state. A remote agent flips between `running` and `idle` between every tool use — the model finishes one turn, the container is idle while it awaits the tool results, then the model runs again. A single observation of `idle` means nothing. Only after `STABLE_IDLE_POLLS` consecutive idle observations with no log growth does the polling loop treat the session as quiescent. Even then, the stable-idle completion path only fires for prompt-mode review tasks (not bughunter mode, which uses the `<remote-review>` tag instead), protecting against false completions triggered by normal tool-round pauses.

State updates in the polling loop are guarded against race conditions. If `TaskStop` kills the task while `pollRemoteSessionEvents` is in-flight, the task's status is already `killed` and `notified` is already `true` when the poll result arrives. The state update function checks `prevTask.status !== 'running'` and returns the task unchanged; the conditional that would call `enqueueRemoteNotification` is skipped. Without this guard, the kill notification and the poll-completion notification would both enqueue, and the parent agent would receive two notifications for the same task.

## The WebSocket Transport

The raw transport is `SessionsWebSocket`, a WebSocket client that connects to `wss://api.anthropic.com/v1/sessions/ws/{sessionId}/subscribe`. Authentication is via Bearer token in the `Authorization` header — the fresh token is fetched on each connection attempt to handle token expiry during long-running sessions.

The implementation branches between Bun's native WebSocket and the `ws` npm package for Node.js. The behavior is identical; the branching accommodates the different event APIs:

```typescript
if (typeof Bun !== 'undefined') {
  const ws = new globalThis.WebSocket(url, {
    headers,
    proxy: getWebSocketProxyUrl(url),
    tls: getWebSocketTLSOptions() || undefined,
  } as unknown as string[])
  ws.addEventListener('open', () => { /* ... */ })
  ws.addEventListener('message', (event: MessageEvent) => { /* ... */ })
} else {
  const { default: WS } = await import('ws')
  const ws = new WS(url, { headers, agent: getWebSocketProxyAgent(url) })
  ws.on('open', () => { /* ... */ })
  ws.on('message', (data: Buffer) => { /* ... */ })
}
```

Once connected, the socket fires a 30-second ping interval (`PING_INTERVAL_MS = 30000`) to keep the connection alive through load balancers and NAT devices that close idle TCP connections.

Reconnection is layered. A clean close from the server has three cases. Close code `4003` (unauthorized) is permanent — the client stops reconnecting immediately. Close code `4001` (session not found) is treated as potentially transient: during CCR's internal compaction, the session may briefly appear stale while the container is between states. The client retries up to `MAX_SESSION_NOT_FOUND_RETRIES = 3` times with linear backoff before giving up. Any other close on a previously-connected socket triggers up to `MAX_RECONNECT_ATTEMPTS = 5` retries at `RECONNECT_DELAY_MS = 2000` milliseconds per attempt. The `onReconnecting` callback fires on each transient close so the UI can show a reconnecting indicator; `onClose` fires only on permanent disconnection.

## The Control Channel

Beyond streaming messages, the WebSocket carries a bidirectional control channel for permission requests. When the remote agent reaches a tool call that requires user approval — a shell command, a file write, anything gated by the permission system — CCR sends a `control_request` message over the same WebSocket:

```typescript
type SDKControlPermissionRequest = {
  subtype: 'can_use_tool'
  tool_name: string
  tool_use_id: string
  input: Record<string, unknown>
}
```

`RemoteSessionManager.handleControlRequest` receives this, stores it in `pendingPermissionRequests` keyed by `request_id`, and fires the `onPermissionRequest` callback. The UI then shows the normal permission prompt — the same one that appears for local tool calls — but with the tool input coming from the remote container instead of the local query loop.

When the user approves or denies, `respondToPermissionRequest` sends a `control_response` back through the WebSocket:

```typescript
const response: SDKControlResponse = {
  type: 'control_response',
  response: {
    subtype: 'success',
    request_id: requestId,
    response: {
      behavior: result.behavior,
      ...(result.behavior === 'allow'
        ? { updatedInput: result.updatedInput }
        : { message: result.message }),
    },
  },
}
this.websocket?.sendControlResponse(response)
```

CCR is waiting for this response before executing the tool. The agent's query loop is blocked on the remote side until the local user approves or denies. This mirrors the local interactive permission flow exactly — the user remains in control of what the remote agent can do.

`remotePermissionBridge.ts` handles the translation problem: the local permission UI needs an `AssistantMessage` to display the tool's arguments, but the remote agent's messages are all on the container. `createSyntheticAssistantMessage` constructs a minimal `AssistantMessage` from the permission request, with a `tool_use` block carrying the tool name and input, so the local UI can render the permission prompt as if it were a local tool call. For tools that exist only on the container (MCP tools, container-specific tools), `createToolStub` builds a minimal `Tool` object with just enough interface to satisfy the permission renderer.

The interrupt path is simpler. When the user presses Escape or Ctrl+C, `cancelSession` sends a `control_request` with `subtype: 'interrupt'` over the WebSocket. CCR receives this and aborts the current API request on the remote side, returning the agent to an idle state. The agent doesn't die — it can be continued with a `SendMessage`. This matches the local Escape behavior, which cancels the current turn but keeps the session alive.

## Persistence Across Sessions

The combination of disk persistence and WebSocket reconnection means remote agents can survive across local restarts. When a remote agent is still running and the user closes their terminal, the task's metadata remains in the session sidecar. When the user runs `claude --resume`, `restoreRemoteAgentTasks` loads the sidecar, reconnects to CCR, and picks up the agent's log from where polling left off. The agent on the container never noticed the interruption — it was running in isolation the entire time.

`lastEventId` tracks the polling position across restarts. On the first poll after restore, `lastEventId` is `undefined` — the client requests all events from the beginning of the session. As events accumulate, `lastEventId` is updated and subsequent polls request only new events since that point. This isn't stored to disk between sessions because the full event log can always be reconstructed from the beginning; the cost of replaying a few hundred events on restore is negligible compared to the complexity of persisting and restoring the event cursor.

The output file at `getTaskOutputPath(taskId)` accumulates the text content of every assistant message the remote agent produces. This is the file that the parent model reads via `TaskOutput` to check progress before the completion notification arrives. Because `appendTaskOutput` appends to disk immediately on each poll, the output file is always current — the parent never has to wait for a polling cycle to complete before reading what the agent has written so far.
