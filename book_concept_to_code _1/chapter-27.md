# Chapter 27: Agent Swarms and Coordinator Mode

Background agents, covered in chapter 24, are single workers that the model spawns to run autonomously while the main conversation continues. A swarm is different: it is a named team of agents, each running in its own terminal pane or process, coordinated by a leader agent that orchestrates their work. The coordinator does not write code itself — it delegates to workers, synthesizes their results, and directs follow-up. The workers do not talk to the user — they talk to the coordinator through a file-based mailbox. The whole system is built on the same Agent and SendMessage tools that chapter 24 described, but the architecture around those tools changes completely.

## Coordinator Mode

`CLAUDE_CODE_COORDINATOR_MODE` is an environment variable that activates a different system prompt and a different tool set. `isCoordinatorMode()` checks this flag:

```typescript
export function isCoordinatorMode(): boolean {
  if (feature('COORDINATOR_MODE')) {
    return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
  }
  return false
}
```

When coordinator mode is active, `getCoordinatorSystemPrompt()` replaces the assistant's normal system prompt with one that explicitly assigns the model a coordinator role. The key constraint is in the first sentence: "You are a coordinator. Your job is to direct workers to research, implement and verify code changes." The coordinator does not use Bash, does not edit files, and does not run tests. Every message the coordinator writes is addressed to the user. Worker results and system notifications are described as "internal signals, not conversation partners — never thank or acknowledge them."

The coordinator's available tools reflect this role. Normal agent tools remain: `Agent` for spawning workers, `SendMessage` for continuing them, `TaskStop` for stopping them. But the file-editing and shell tools are absent — the coordinator's job is to think and direct, not to act.

`matchSessionMode` handles resume: if a session was started in coordinator mode and the user resumes it without the flag set, the function flips the environment variable to restore the correct mode. The reverse applies too — resuming a normal session with the coordinator flag set switches the mode back. This prevents the coordinator's specialized prompt from being injected into a session that was started normally.

## The Orchestration Workflow

The coordinator's system prompt teaches a four-phase workflow that maps to how software tasks actually work:

| Phase | Who | Purpose |
|-------|-----|---------|
| Research | Workers (parallel) | Investigate codebase, find files, understand the problem |
| Synthesis | Coordinator | Read findings, understand the problem, write implementation specs |
| Implementation | Workers | Make targeted changes per spec, commit |
| Verification | Workers | Prove the changes work |

The synthesis phase is described as "your most important job." The system prompt explicitly prohibits delegating understanding: "Never write 'based on your findings' or 'based on the research.' These phrases delegate understanding to the worker instead of doing it yourself." A synthesized spec proves the coordinator understood the research by including specific file paths, line numbers, and exactly what to change. A well-synthesized spec is the same whether the coordinator continues the research worker or spawns a fresh implementation worker — the quality of the spec determines the outcome regardless of which worker runs it.

The continue-vs-spawn decision is also addressed explicitly:

| Situation | Action | Reason |
|-----------|--------|--------|
| Research explored exactly the files that need editing | Continue | Worker already has the files in context |
| Research was broad but implementation is narrow | Spawn fresh | Avoid dragging along exploration noise |
| Correcting a failure | Continue | Worker has the error context |
| Verifying code a different worker just wrote | Spawn fresh | Verifier should see the code with fresh eyes |
| Wrong approach entirely | Spawn fresh | Wrong-approach context pollutes the retry |

The system prompt also characterizes verification as "proving the code works, not confirming it exists" — a verifier that rubber-stamps weak work undermines everything. The system prompt explicitly warns that a verifier should be skeptical, investigate failures rather than dismissing them as unrelated, and try edge cases, not just re-run the implementation worker's test suite.

## The Team File

`TeamCreate` is the tool that creates a swarm. It takes a `team_name` and an optional `description` and `agent_type`, then writes a team file to `~/.claude/teams/<sanitized-name>/config.json`:

```typescript
export type TeamFile = {
  name: string
  description?: string
  createdAt: number
  leadAgentId: string
  leadSessionId?: string
  hiddenPaneIds?: string[]
  teamAllowedPaths?: TeamAllowedPath[]
  members: Array<{
    agentId: string
    name: string
    agentType?: string
    model?: string
    prompt?: string
    color?: string
    joinedAt: number
    tmuxPaneId: string
    cwd: string
    worktreePath?: string
    sessionId?: string
    subscriptions: string[]
    backendType?: BackendType
    isActive?: boolean
    mode?: PermissionMode
  }>
}
```

Agent IDs in a swarm follow the format `agentName@teamName` — for example, `researcher@security-audit`. The team lead's agent ID is `team-lead@security-audit`. This format lets any part of the system derive the agent's identity from the team relationship without a separate lookup. The `@` character is sanitized to `-` in path contexts to avoid ambiguity.

`TeamCreate` also resets the task list directory for the new team and registers the team for session-end cleanup. The cleanup registration exists because teams were previously left on disk forever unless the coordinator explicitly called `TeamDelete` — which didn't always happen if the session ended abnormally. Teams created in a session are now cleaned up on process exit unless `TeamDelete` was already called.

One coordinator can lead only one team at a time. Calling `TeamCreate` while `appState.teamContext.teamName` is already set throws immediately: "A leader can only manage one team at a time. Use TeamDelete to end the current team before creating a new one." This is enforced at the tool level, not the prompt level — no amount of coordinator prompt engineering can bypass it.

## Backend Detection

Teammates can run in three execution modes: tmux panes, iTerm2 native panes (via the `it2` CLI), or in-process. The detection priority is fixed and cached for the lifetime of the session:

1. If running inside an existing tmux session, use tmux. Always — even if inside iTerm2.
2. If running in iTerm2 with the `it2` CLI available, use iTerm2's native split panes.
3. If in iTerm2 without `it2`, fall back to tmux if available, and set `needsIt2Setup: true` so the UI can prompt for setup.
4. If not in tmux or iTerm2, use tmux if available (creating an external session).
5. If nothing is available and the session is non-interactive (SDK mode), use in-process.

The `TeammateExecutor` interface abstracts all three backends:

```typescript
export type TeammateExecutor = {
  readonly type: BackendType
  isAvailable(): Promise<boolean>
  spawn(config: TeammateSpawnConfig): Promise<TeammateSpawnResult>
  sendMessage(agentId: string, message: TeammateMessage): Promise<void>
  terminate(agentId: string, reason?: string): Promise<boolean>
  kill(agentId: string): Promise<boolean>
  isActive(agentId: string): Promise<boolean>
}
```

For pane-based backends (tmux and iTerm2), `spawn` creates a new terminal pane and starts a Claude Code process in it with the teammate's environment variables set: `CLAUDE_CODE_AGENT_ID` (the `agentName@teamName` identifier), `CLAUDE_TEAM_NAME`, and the team's permission configuration. For the in-process backend, `spawn` launches a lightweight Claude Code process inside the same Node.js runtime with an isolated context — no new terminal window, no tmux pane.

`getTeammateExecutor` returns the appropriate executor. Its `preferInProcess` parameter lets callers in non-interactive contexts (the SDK, automated tests) explicitly request in-process execution without modifying environment variables.

The `inProcessFallbackActive` flag handles the case where pane spawning fails at runtime because the environment changed: if tmux was available at startup but a spawn attempt fails, subsequent spawns fall back to in-process permanently for that session.

## Teammate Initialization and the Stop Hook

Every teammate registers a `Stop` hook in `initializeTeammateHooks`. The hook fires when the teammate's turn ends — after the model writes its final response but before the process goes idle. The hook does two things:

1. It marks the teammate as inactive in the team file by calling `setMemberActive(teamName, agentName, false)`. This updates the `isActive` field in the member record so the leader's UI and `TeamDelete` can see that the teammate is not currently processing.

2. It writes an idle notification to the leader's mailbox:

```typescript
const notification = createIdleNotification(agentName, {
  idleReason: 'available',
  summary: getLastPeerDmSummary(messages),
})
await writeToMailbox(leadAgentName, {
  from: agentName,
  text: jsonStringify(notification),
  timestamp: new Date().toISOString(),
  color: getTeammateColor(),
})
```

This is how the coordinator learns that a worker has finished its task. The notification arrives as a new message in the coordinator's inbox, which is then injected into the coordinator's conversation as a `<task-notification>` XML block — the same format used by background agents in chapter 24. The coordinator sees the worker's completion, reads its result, and decides what to do next.

The `getLastPeerDmSummary` call extracts a short summary from the last DM (direct message) in the teammate's conversation, giving the coordinator a preview of the result before it reads the full output file.

## The Mailbox System

Each agent in a swarm has an inbox file at `~/.claude/teams/<team>/inboxes/<agent-name>.json`. The file stores an array of `TeammateMessage` objects, each with `from`, `text`, `timestamp`, `read`, and optionally `color` and `summary`.

`writeToMailbox` appends a message to a recipient's inbox using a file lock:

```
const LOCK_OPTIONS = {
  retries: {
    retries: 10,
    minTimeout: 5,
    maxTimeout: 100,
  },
}
```

The lock prevents concurrent writes from multiple teammates — in a large swarm where several workers finish simultaneously, their idle notifications could collide without serialization. The retry configuration lets concurrent writers queue rather than fail: up to ten retries with 5–100ms backoff between them.

The `useInboxPoller` hook in the UI polls the leader's inbox on a regular interval and injects new messages into the conversation. This is the bridge between the file-based mailbox and the model's conversation context — the coordinator doesn't watch the filesystem directly; the UI layer reads and delivers messages.

## Permission Propagation

A key operational problem in swarms is permissions: the coordinator has already answered permission prompts for the tools it uses, but each worker starts fresh and would ask again for every file write, every shell command. `teamAllowedPaths` in the team file solves this at the policy level.

When the coordinator approves a path for a tool, that approval can be written to the team file's `teamAllowedPaths` array. When a new teammate starts, `initializeTeammateHooks` reads the team file and applies each allowed path as a permission rule in the teammate's `toolPermissionContext`:

```typescript
for (const allowedPath of teamFile.teamAllowedPaths) {
  const ruleContent = allowedPath.path.startsWith('/')
    ? `/${allowedPath.path}/**`
    : `${allowedPath.path}/**`
  setAppState(prev => ({
    ...prev,
    toolPermissionContext: applyPermissionUpdate(
      prev.toolPermissionContext,
      {
        type: 'addRules',
        rules: [{ toolName: allowedPath.toolName, ruleContent }],
        behavior: 'allow',
        destination: 'session',
      },
    ),
  }))
}
```

This means a coordinator that approves writes to `src/` once can have that approval propagate to all subsequent teammates without the user being prompted repeatedly. The approval is scoped to the path glob, not to specific files, so it covers the entire subtree.

For in-process teammates, `leaderPermissionBridge.ts` provides a different mechanism. In-process teammates share the leader's Node.js runtime, so they can surface permission dialogs through the leader's UI rather than through their own — they look like local tool calls from the leader's perspective. The bridge registers the leader's `setToolUseConfirmQueue` and `setToolPermissionContext` functions as module-level singletons that in-process teammates call when requesting permission. This makes in-process teammate permission prompts appear identical to the leader's own permission prompts in the terminal.

## Cleanup and TeamDelete

`TeamDelete` shuts down a swarm. Before it cleans up directories, it checks whether any non-lead members are still active:

```typescript
const activeMembers = nonLeadMembers.filter(m => m.isActive !== false)
if (activeMembers.length > 0) {
  return {
    data: {
      success: false,
      message: `Cannot cleanup team with ${activeMembers.length} active member(s): ${memberNames}. Use requestShutdown to gracefully terminate teammates first.`,
    },
  }
}
```

`isActive !== false` is the guard, not `isActive === true`, because a member that has never been updated (a new teammate that hasn't finished its first turn) has `isActive === undefined`. Treating undefined as active is conservative — it prevents premature cleanup of a teammate that just spawned and hasn't had a chance to mark itself active yet.

After confirming all non-lead members are idle, `cleanupTeamDirectories` removes the team's directory from `~/.claude/teams/` including the config file, inbox files, and any task list associated with the team. The teammate color assignments are cleared so a new team starts with a fresh palette. The `leaderTeamName` state is cleared so `getTaskListId()` falls back to the session ID rather than the now-deleted team name.

## Worker Context Isolation

A key property of swarm workers is that they start with a clean conversation context. Workers cannot see the coordinator's conversation — they know only what the coordinator tells them in each `Agent` prompt or `SendMessage`. This is why the system prompt stresses that every prompt must be self-contained: "Workers can't see your conversation. Every prompt must be self-contained with everything the worker needs."

This isolation is a feature, not a limitation. Workers that start fresh cannot be influenced by earlier conversation noise, user tangents, or the coordinator's internal monologue. A verifier spawned to check an implementation worker's output starts with only the verification task — it cannot inherit the implementation worker's assumptions about the problem. The isolation forces explicit communication, which in turn forces the coordinator to actually understand each worker's output rather than blindly forwarding context from one worker to another.

The scratchpad directory, when enabled via feature gate, provides the one exception to this isolation: a shared filesystem location that workers can read and write to persist cross-worker knowledge. Files in the scratchpad are accessible without permission prompts, making it the appropriate place for intermediate artifacts — research summaries, schemas, API contracts — that multiple workers need to share without going through the coordinator's conversation.
