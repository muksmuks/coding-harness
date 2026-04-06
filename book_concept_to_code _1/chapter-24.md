# Chapter 24: Spawning and Coordinating Sub-Agents

The difference between a synchronous agent and an asynchronous one is not about computation — both run the same query loop, calling the same tools against the same model. The difference is about where the parent is while the child runs. A synchronous agent blocks the parent's tool call until it finishes; the parent's conversation is frozen, waiting. An asynchronous agent lets the parent continue: it spawns the child, returns a launch confirmation immediately, and the child's completion arrives later as a task notification injected into the parent's conversation. That notification looks like a user message but isn't — it's a system signal carrying the child's result inside `<task-notification>` XML that the model is taught to distinguish from real user input.

## The Task State Machine

Every background agent has a corresponding `LocalAgentTaskState` object in the shared `AppState.tasks` map. The task ID is the agent ID — a UUID-format string that uniquely identifies the agent across the session. The state carries everything the UI and coordination layer need:

```typescript
type LocalAgentTaskState = TaskStateBase & {
  type: 'local_agent'
  agentId: string
  prompt: string
  selectedAgent?: AgentDefinition
  agentType: string
  abortController?: AbortController
  status: 'running' | 'completed' | 'failed' | 'killed'
  result?: AgentToolResult
  progress?: AgentProgress
  pendingMessages: string[]
  isBackgrounded: boolean
  retain: boolean
  diskLoaded: boolean
  evictAfter?: number
}
```

The `pendingMessages` array is how inter-agent communication works at the sub-loop level. When the parent calls `SendMessage` targeting a running agent, `queuePendingMessage` appends the message text to the array. The child's query loop drains this array at tool-round boundaries via `drainPendingMessages` — meaning at the end of each turn, before the next API request, the child picks up any messages that arrived since its last response. The drain is atomic: it reads the pending array and clears it in a single state update, so a concurrent write from a second `SendMessage` during the drain window queues into the next boundary rather than getting lost.

`isBackgrounded` and `retain` are UI coordination flags. `isBackgrounded` distinguishes agents that started in foreground mode (running inline while the user watches a spinner) from those that launched immediately into the background. `retain` is set by the transcript viewer when the user opens an agent's conversation panel — while a task is retained, `runAsyncAgentLifecycle` appends each new message to the task's in-memory `messages` array so the transcript view updates live without disk reads.

## Registering Background Agents

`registerAsyncAgent` is the function that creates a background task from scratch. It gets called when the agent tool decides to run asynchronously — either because `run_in_background: true` was passed, or because the agent definition has `background: true`. The function initializes the `LocalAgentTaskState`, creates an `AbortController` (or a child of the parent's controller if a `parentAbortController` is provided — this ensures in-process teammates' subagents abort with the teammate), registers a cleanup handler that kills the agent on process shutdown, and calls `registerTask` to write the state into `AppState.tasks`:

```typescript
const abortController = parentAbortController
  ? createChildAbortController(parentAbortController)
  : createAbortController()

const taskState: LocalAgentTaskState = {
  ...createTaskStateBase(agentId, 'local_agent', description, toolUseId),
  status: 'running',
  pendingMessages: [],
  isBackgrounded: true,
  retain: false,
  diskLoaded: false,
  // ...
}

const unregisterCleanup = registerCleanup(async () => {
  killAsyncAgent(agentId, setAppState)
})
taskState.unregisterCleanup = unregisterCleanup
registerTask(taskState, setAppState)
```

The output file symlink is created immediately via `initTaskOutputAsSymlink`, pointing to the agent's transcript path. When the parent's model wants to check on progress before the notification arrives, it can read this file — the symlink always points to the latest transcript content because it's written by `runAgent` as the child runs.

Foreground agents — those that start running inline — go through `registerAgentForeground` instead. The key difference is a background signal promise:

```typescript
const backgroundSignal = new Promise<void>(resolve => {
  resolveBackgroundSignal = resolve
})
backgroundSignalResolvers.set(agentId, resolveBackgroundSignal!)
```

While the child runs, the parent's `AgentTool.call()` waits on this promise in a race against the agent completing. If the agent finishes before the user decides to background it, the race resolves to completion and the result returns synchronously. If the user presses a key to background the agent (or the auto-background timer fires after 120 seconds), the signal resolves early and `AgentTool.call()` returns the `async_launched` response — the child continues running as a background task, and the parent's conversation unfolds normally. The child never knows it was moved from foreground to background; from its perspective it's just running a query loop.

## The Notification Protocol

When a background agent finishes — whether successfully, with failure, or via kill signal — `enqueueAgentNotification` constructs an XML message and pushes it into the pending notification queue:

```typescript
const message = `<${TASK_NOTIFICATION_TAG}>
<${TASK_ID_TAG}>${taskId}</${TASK_ID_TAG}>${toolUseIdLine}
<${OUTPUT_FILE_TAG}>${outputPath}</${OUTPUT_FILE_TAG}>
<${STATUS_TAG}>${status}</${STATUS_TAG}>
<${SUMMARY_TAG}>${summary}</${SUMMARY_TAG}>${resultSection}${usageSection}${worktreeSection}
</${TASK_NOTIFICATION_TAG}>`

enqueuePendingNotification({ value: message, mode: 'task-notification' })
```

The `<task-id>` element is the agent ID. The `<status>` is `completed`, `failed`, or `killed`. The `<result>` section carries the agent's final assistant text when status is `completed`. The `<usage>` block provides total tokens, tool uses, and duration in milliseconds. When the agent ran in an isolated worktree, a `<worktree>` block carries the worktree path and branch name so the parent knows where to find the changes.

The notification sits in the queue until the main conversation loop's next turn. At that point the queue is drained and the notifications become user-turn messages that the model reads as context. The `toolUseId` embedded in the notification links back to the original `Agent` tool call that launched this background agent — the model can correlate which agent finished without scanning the conversation history.

One subtle correctness requirement: `completeAgentTask` sets the task's status to `completed` before `classifyHandoffIfNeeded` and `getWorktreeResult` are called, both of which can take significant time (an API round-trip and git operations respectively). This ordering is intentional. `TaskOutput` with `block=true` polls task status to know when to unblock a waiting agent; if the status transition waited for the classifier and git cleanup, the waiting agent would hang for the duration of those operations. Marking complete first, then computing embellishments, keeps the coordination protocol responsive.

## Sending Messages to Running Agents

`SendMessage` is the tool that lets agents and the coordinator communicate with running workers. Its routing logic has three cases in priority order.

When `to` is a registered agent name or a valid agent ID format, `SendMessage` looks up the corresponding task in `AppState.tasks`. If the task is `running`, it calls `queuePendingMessage` — the message will arrive at the agent's next tool boundary. If the task has stopped (status is `completed`, `failed`, or `killed`), `SendMessage` calls `resumeAgentBackground` to restart the agent with the new message as its prompt, picking up from where the transcript left off.

When `to` is `"*"`, `SendMessage` broadcasts to all teammates by writing to each team member's mailbox file via `writeToMailbox`. Broadcast is for team announcements, not for in-process background agents — the `pendingMessages` queue approach applies only to named targets.

When `to` is a `bridge:session-id` address (with the UDS inbox feature enabled), `SendMessage` calls `postInterClaudeMessage` to route the message through Anthropic's infrastructure to a different Claude session, potentially on a different machine. This path requires explicit user consent via `checkPermissions` returning `'ask'` with `safetyCheck` as the reason — cross-machine prompt injection must be bypass-immune, so even `bypassPermissions` mode doesn't auto-allow it.

## Resuming Agents from Transcript

`resumeAgentBackground` reconstructs an agent from disk when `SendMessage` addresses a stopped or evicted agent. It reads two things in parallel: the agent's sidechain transcript from `getAgentTranscript` and its metadata from `readAgentMetadata`. The transcript carries the full message history. The metadata carries the agent type, model, description, worktree path, and similar fields that were written by `runAgent` when the agent was first spawned.

The messages from the transcript go through three filters before being used as the resumed agent's starting context:

```typescript
const resumedMessages = filterWhitespaceOnlyAssistantMessages(
  filterOrphanedThinkingOnlyMessages(
    filterUnresolvedToolUses(transcript.messages),
  ),
)
```

`filterUnresolvedToolUses` removes tool_use blocks that have no corresponding tool_result — which happens when the agent was killed mid-turn, leaving an incomplete API exchange. `filterOrphanedThinkingOnlyMessages` removes assistant messages that contain only thinking blocks with no text or tool_use, which are artifact of extended thinking that can appear in transcripts. `filterWhitespaceOnlyAssistantMessages` removes empty turns. Together these filters make the resumed transcript valid API input — the API requires that every tool_use has a tool_result, so an unfiltered mid-turn kill would produce a request that the API rejects.

The new message — the one passed to `SendMessage` — is appended after the filtered history and becomes the prompt for the resumed loop. `reconstructForSubagentResume` rebuilds the content replacement state from the saved transcript, ensuring tool result storage (the mechanism that replaces large tool outputs with placeholders to save tokens) is consistent with the resumed message history. The worktree path is verified to exist before use; if it was cleaned up externally, the agent falls back to the parent working directory rather than crashing.

## Coordinator Mode

Coordinator mode is an opt-in session configuration (`CLAUDE_CODE_COORDINATOR_MODE=1`) that transforms the main agent into a pure orchestrator. In this mode, the main agent's tool pool is restricted to `AgentTool`, `SendMessage`, `TaskStop`, and `SyntheticOutput` — it cannot read files, run bash commands, or make edits directly. Its only job is to spawn workers, direct them via messages, and synthesize their results.

The coordinator's system prompt is substantial because the orchestration task is cognitively demanding. The key instructions are: don't delegate work you can answer directly; never fabricate or predict worker results; when a worker's findings arrive, synthesize before directing follow-up; choose between continuing an existing worker (when it has useful context) versus spawning a fresh one (when the existing context would be noise):

```
When continuing a worker with SendMessage, it has full context from its previous run:
// Continuation — worker finished research, now give it a synthesized spec
SendMessage({ to: "xyz-456", message: "Fix the null pointer in src/auth/validate.ts:42. The user field is undefined when Session.expired is true but the token is still cached..." })

// Anti-pattern — lazy delegation
Agent({ prompt: "Based on your findings, fix the auth bug", ... })
```

The prohibition on lazy delegation isn't aesthetic — it's about context and correctness. When the coordinator hands off understanding with "based on your findings," it's relying on the worker to have the specific file paths, line numbers, and types that the coordinator should have absorbed. The worker doesn't have the coordinator's conversation; it only has its own previous transcript. Synthesized instructions with specific locations are what make continued workers productive.

`getCoordinatorUserContext` generates context injected into every coordinator turn telling it what tools workers have available. This is derived programmatically from `ASYNC_AGENT_ALLOWED_TOOLS`, minus the internal tools (`TeamCreate`, `TeamDelete`, `SendMessage`, `SyntheticOutput`) that are coordinator-only. If a scratchpad directory is configured and the feature gate is on, its path appears in this context as well: workers can read and write there without permission prompts, useful for passing structured data between workers without going through the coordinator's conversation. The coordinator system prompt explains that the scratchpad is for durable cross-worker knowledge and that workers can structure it however fits the work.

## The Parallel Execution Model

The most important performance characteristic of coordinator mode is that multiple `Agent` tool calls in a single assistant turn run concurrently. When the coordinator's message to the API includes two `Agent` tool calls, both `call()` invocations run in parallel — each spawns its own background agent, both return `async_launched` results, and both agents run their query loops simultaneously. The coordinator's next turn begins once both `Agent` tool calls have returned (since tool results need to be assembled before the next request), but the agent loops continue asynchronously.

The coordinator prompt is explicit about this: "launch independent workers concurrently whenever possible — don't serialize work that can run simultaneously." A coordinator that awaits each research worker sequentially would be throwing away the parallel execution model entirely. The practical shape of coordinator work is a fan-out — multiple research workers in parallel — followed by synthesis in the coordinator, followed by a fan-out of implementation workers, followed by verification.

Worker results arrive as `<task-notification>` user-role messages injected between turns. Each notification carries the agent ID under `<task-id>`, which the coordinator can use as the `to` field in subsequent `SendMessage` calls to continue that worker. The coordinator doesn't spawn a new agent to follow up on a research result if the same worker's context would be useful — it sends a new prompt to the existing agent via `SendMessage`, and the agent resumes from its transcript with full awareness of what it already explored.

The decision between "continue this worker" and "spawn a fresh one" is a context-efficiency judgment. When a research worker has spent ten turns exploring exactly the files that need editing, continuing it means the implementation phase starts with those files already in the context window. When the research was broad and the implementation is narrow, dragging along fifteen turns of exploration adds noise — a fresh worker with a precise spec and a clean context window is faster. The coordinator prompt documents this tradeoff with a table, but the underlying principle is: continue when the worker's existing context overlaps with the next task; spawn fresh when it doesn't.
