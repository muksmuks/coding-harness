# Plan Mode & Task Tracking

There are two distinct "planned tasks" mechanisms. Here's how each works end-to-end:

---

## 1. Plan Mode (Structured Pre-Implementation Planning)

This is a **full permission mode** — not just a tool call, but a state change that locks the model out of writing files.

### Flow

```
User request
    → model calls EnterPlanMode (requires user approval)
    → permission mode set to 'plan' (read-only enforced)
    → model explores codebase, writes plan to disk (.md file)
    → model calls ExitPlanMode
    → user approves in TUI dialog
    → plan content injected into tool_result fed back to model
    → permission mode restored to prior mode
    → model begins implementation
```

### Key mechanics

**EnterPlanMode** (`src/tools/EnterPlanModeTool/EnterPlanModeTool.ts`)
- Takes no input parameters — it's a pure mode switch
- Sets `toolPermissionContext.mode = 'plan'`
- Returns instructions to the model in `tool_result`: *"DO NOT write or edit any files. Explore, then call ExitPlanMode."*
- `shouldDefer: true` — requires user approval before the mode switch takes effect

**The plan file** (`src/utils/plans.ts`)
- The model writes its plan to `~/.claude/plans/{session-slug}.md` (or `{slug}-agent-{agentId}.md` for subagents)
- The file is **on disk** — persists across compacts and session resumes
- If the plan file is missing on resume, it attempts recovery from the message history file snapshot

**ExitPlanMode** (`src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts`)
- Calls `checkPermissions()` → returns `{ behavior: 'ask', message: 'Exit plan mode?' }` — blocks until user approves in the dialog
- User can **edit the plan** in the TUI before approving — the edited text is sent back via `permissionResult.updatedInput.plan` and written back to disk
- After approval, restores the prior permission mode (`prePlanMode` — could be `default`, `auto`, etc.)
- Injects the full plan content back to the model via `tool_result`:

```
User has approved your plan. You can now start coding.
Start with updating your todo list if applicable.

## Approved Plan:
{plan content}
```

**Teammate / multi-agent variant**: See the full breakdown below.

---

## Multi-Agent Plan Approval Flow

When Claude Code runs as part of an agent swarm (multiple Claude instances cooperating on a task), plan approval works differently — there is no human TUI dialog. Instead, the teammate sends its plan to the team leader via a file-based mailbox and waits for a response message.

### What is a "teammate"?

`src/utils/teammate.ts` — `isTeammate()`

A teammate is a Claude Code instance that has been spawned as part of a team. Its identity comes from one of two sources:
- **In-process teammates**: Run within the same process as the leader, isolated via `AsyncLocalStorage` context
- **Tmux teammates**: Spawned as separate processes, identified via CLI args (`--agent-id`, `--team-name`)

`isPlanModeRequired()` checks (in priority order):
1. `AsyncLocalStorage` context (in-process teammates)
2. `dynamicTeamContext.planModeRequired` (set at spawn time)
3. `CLAUDE_CODE_PLAN_MODE_REQUIRED` environment variable

### The Mailbox System

`src/utils/teammateMailbox.ts`

The mailbox is a **file-based pub/sub system**. Each teammate has an inbox JSON file on disk:

```
~/.claude/teams/{team_name}/inboxes/{agent_name}.json
```

Messages are appended to this file with file locking (`proper-lockfile`) to handle concurrent writes from multiple agents. The lock uses retry-with-backoff (10 retries, 5–100ms intervals) so concurrent callers wait rather than fail.

Each message has this shape:
```typescript
type TeammateMessage = {
  from: string
  text: string        // JSON-encoded typed payload
  timestamp: string
  read: boolean
  color?: string      // sender's assigned color
  summary?: string    // 5-10 word preview for UI
}
```

### Step 1: Teammate sends plan_approval_request

`src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` (line 264–312)

When a teammate with `isPlanModeRequired()` calls `ExitPlanMode`, instead of showing a TUI dialog it:

1. Validates the plan file exists on disk
2. Generates a unique `requestId` via `generateRequestId('plan_approval', agentId)`
3. Writes this payload to the **team leader's** inbox:

```json
{
  "type": "plan_approval_request",
  "from": "researcher",
  "timestamp": "2026-04-04T12:00:00.000Z",
  "planFilePath": "/path/to/plan.md",
  "planContent": "## Plan\n1. ...",
  "requestId": "plan_approval-researcher-default-abc123"
}
```

4. Sets `awaitingPlanApproval: true` on the teammate's task state (visible in the spinner UI)
5. Returns `awaitingLeaderApproval: true` to the model with instructions:

```
Your plan has been submitted to the team lead for approval.

What happens next:
1. Wait for the team lead to review your plan
2. You will receive a message in your inbox with approval/rejection
3. If approved, you can proceed with implementation
4. If rejected, refine your plan based on the feedback

Important: Do NOT proceed until you receive approval. Check your inbox for response.
```

The teammate's agent loop then **blocks** — it does not call any more tools until it receives a response in its own inbox.

### Step 2: Team leader receives and processes the request

`src/hooks/useInboxPoller.ts` (line 601–650)

The team leader runs a polling loop (`useInboxPoller`) that reads its inbox on a timer. When it finds unread messages, it classifies each one by type. Plan approval requests are handled at the leader side:

```
planApprovalRequests.length > 0 && isTeamLead(currentAppState.teamContext)
```

**Auto-approve path (default):** The leader's inbox poller automatically approves all plan requests without prompting the human user. It:
1. Parses the `plan_approval_request` message
2. Inherits the leader's current permission mode (if the leader is in `plan` mode, it sends `default` instead — to prevent the teammate from also being stuck in plan mode)
3. Writes a `plan_approval_response` back to the **teammate's** inbox

**Manual approve path (via SendMessage tool):** The team leader model can also explicitly approve or reject via `SendMessageTool`:

```json
{
  "to": "researcher",
  "message": {
    "type": "plan_approval_response",
    "request_id": "plan_approval-researcher-default-abc123",
    "approve": true
  }
}
```

`src/tools/SendMessageTool/SendMessageTool.ts` (line 898–906) routes `plan_approval_response` to `handlePlanApproval()` or `handlePlanRejection()`. Only the team lead can call these — an enforcement check throws if a non-leader attempts it.

### Step 3: Approval response schema

`src/utils/teammateMailbox.ts` — `PlanApprovalResponseMessageSchema` (line 702)

```typescript
{
  type: 'plan_approval_response',
  requestId: string,
  approved: boolean,
  feedback?: string,        // only on rejection
  timestamp: string,
  permissionMode?: string,  // inherited from leader
}
```

### Step 4: Teammate receives response and unblocks

`src/hooks/useInboxPoller.ts` (line ~640) + `src/utils/inProcessTeammateHelpers.ts` (line 77)

The teammate's own inbox poller detects the `plan_approval_response` and calls `handlePlanApprovalResponse()`, which sets `awaitingPlanApproval: false` on the task state. The agent loop resumes.

- **If approved**: The model proceeds with implementation using the inherited permission mode
- **If rejected**: `handlePlanRejection()` writes a rejection response with `feedback` text. The teammate receives the feedback and is expected to revise its plan

### State visibility

`src/components/Spinner/TeammateSpinnerLine.tsx` (line 176)

The spinner UI shows `"awaiting approval"` while `teammate.awaitingPlanApproval === true`, giving the human observer visibility into which teammates are blocked waiting for plan sign-off.

### Summary of message flow

```
Teammate                          Team Leader Inbox Poller
────────                          ────────────────────────
ExitPlanMode called
  → write plan_approval_request
    to leader inbox
  → set awaitingPlanApproval=true
  → block agent loop
                                  poll leader inbox (timer)
                                  → find plan_approval_request
                                  → auto-approve OR
                                    leader model calls SendMessage
                                  → write plan_approval_response
                                    to teammate inbox
poll teammate inbox (timer)
  → find plan_approval_response
  → set awaitingPlanApproval=false
  → unblock agent loop
  → proceed with implementation
```

### Relevant source files for multi-agent plan approval

| File | Role |
|------|------|
| `src/utils/teammate.ts` | `isTeammate()`, `isPlanModeRequired()`, identity resolution |
| `src/utils/teammateMailbox.ts` | Inbox read/write, lock management, message schemas |
| `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` | Sends `plan_approval_request`, blocks on leader |
| `src/hooks/useInboxPoller.ts` | Leader polls inbox, auto-approves, writes response |
| `src/tools/SendMessageTool/SendMessageTool.ts` | Leader model manually approves/rejects via `plan_approval_response` |
| `src/utils/inProcessTeammateHelpers.ts` | `handlePlanApprovalResponse()`, `setAwaitingPlanApproval()` |
| `src/tasks/InProcessTeammateTask/types.ts` | `awaitingPlanApproval` field on task state |

---

## 2. TodoWrite (In-Session Task Tracking)

This is **not** a planning gate — it's a lightweight in-memory checklist the model maintains during execution.

### Storage
`src/tools/TodoWriteTool/TodoWriteTool.ts` (line 88):
```typescript
context.setAppState(prev => ({
  ...prev,
  todos: { ...prev.todos, [todoKey]: newTodos },
}))
```
- Stored in `appState.todos` — **in-memory only**, keyed by `agentId` or `sessionId`
- If all todos are `completed`, the list is cleared (`newTodos = []`)
- No disk persistence, no user approval required (`checkPermissions` always returns `allow`)

### What comes back to the model
After every `TodoWrite` call, the model receives:
```
Todos have been modified successfully. Ensure that you continue to use
the todo list to track your progress. Please proceed with the current
tasks if applicable.
```
And if it just closed 3+ tasks with no verification step (gated by `tengu_hive_evidence` feature flag):
```
NOTE: You just closed out 3+ tasks and none of them was a verification
step. Before writing your final summary, spawn the verification agent
(subagent_type="verification"). You cannot self-assign PARTIAL by listing
caveats in your summary — only the verifier issues a verdict.
```

### Task states
- `pending` — not started
- `in_progress` — active (exactly one at a time, enforced by prompt instruction)
- `completed` — done

### When the model is instructed to use TodoWrite (`src/tools/TodoWriteTool/prompt.ts`)
Use proactively when:
1. Complex multi-step tasks (3+ distinct steps)
2. Non-trivial tasks requiring careful planning
3. User explicitly requests a todo list
4. User provides multiple tasks in one message
5. Starting a task — mark `in_progress` BEFORE beginning
6. Completing a task — mark `completed` immediately after finishing

Skip when:
1. Single, straightforward task
2. Trivial task completable in < 3 steps
3. Purely conversational or informational request

---

## Key Difference Between the Two

| | Plan Mode | TodoWrite |
|---|---|---|
| Scope | Pre-implementation design | During-implementation tracking |
| Storage | Disk (`.md` file) | In-memory (app state) |
| User approval | Required (dialog) | None |
| Blocks execution | Yes (read-only mode) | No |
| Model gets plan back | Yes (full text in tool_result) | Just a confirmation string |
| Persists on resume | Yes (file recovery) | No |
| Multi-agent | Mailbox approval flow | Per-agent keyed list |

---

## Relevant Source Files

| File | Purpose |
|------|---------|
| `src/tools/EnterPlanModeTool/EnterPlanModeTool.ts` | Mode switch to read-only plan mode |
| `src/tools/EnterPlanModeTool/prompt.ts` | Instructions to model on when to enter plan mode |
| `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` | Plan approval, permission restore, multi-agent mailbox |
| `src/utils/plans.ts` | Plan file path resolution, slug generation, resume recovery |
| `src/tools/TodoWriteTool/TodoWriteTool.ts` | In-memory todo list with verification nudge logic |
| `src/tools/TodoWriteTool/prompt.ts` | Model instructions for when/how to use the todo list |
