# Chapter 18: The Permission System

Every tool call the model makes is a potential action in the world: a file gets modified, a process gets spawned, a network request goes out. Some of these actions are safe and routine — reading a file the user just mentioned, running a linter, searching for a string. Others carry real risk — deleting a directory, pushing to a remote repository, executing an unfamiliar shell script. The permission system is the gate between the model's intentions and the operating system's execution, and it has to make the right call for both kinds of actions without annoying the user every thirty seconds.

The architecture is a decision pipeline. A tool call enters one end, passes through a sequence of checks in a fixed order, and exits with one of three behaviors: `allow` (run the tool immediately), `deny` (reject with an error), or `ask` (show a prompt and wait for user approval). Each stage of the pipeline can short-circuit and return early, or it can pass the decision to the next stage. By the time the call reaches the end, it has been filtered through policy rules, global mode, tool-level logic, content-specific rules, safety overrides, and finally the user if no earlier stage resolved it.

## The Three-Outcome Type

The foundational type is `PermissionDecision`, a discriminated union of the three possible outcomes:

```typescript
type PermissionBehavior = 'allow' | 'deny' | 'ask'

type PermissionAllowDecision = {
  behavior: 'allow'
  updatedInput?: { [key: string]: unknown }  // tool may modify input before execution
  decisionReason?: PermissionDecisionReason
}

type PermissionAskDecision = {
  behavior: 'ask'
  message: string
  suggestions?: PermissionUpdate[]
  blockedPath?: string
  decisionReason?: PermissionDecisionReason
}

type PermissionDenyDecision = {
  behavior: 'deny'
  message: string
  decisionReason: PermissionDecisionReason
}

type PermissionDecision =
  | PermissionAllowDecision
  | PermissionAskDecision
  | PermissionDenyDecision
```

There is also `PermissionResult`, which adds a fourth variant: `passthrough`. Individual tools return `passthrough` when they have no opinion on whether the current invocation should be allowed — the decision should fall through to the next stage. Only the top-level pipeline converts `passthrough` to `ask` at the end, because `passthrough` has no meaning outside the pipeline itself.

```typescript
// src/permissions.ts
type PermissionResult = {
  behavior: 'allow' | 'deny' | 'ask' | 'passthrough'
  message?: string
  updatedInput?: { [key: string]: unknown }
  blockedPath?: string
  decisionReason?: PermissionDecisionReason
}
```

The `decisionReason` field is how the system communicates *why* a decision was made. It's a discriminated union keyed by `type`:

```typescript
type PermissionDecisionReason =
  | { type: 'rule'; rule: PermissionRule }
  | { type: 'mode'; mode: PermissionMode }
  | { type: 'safetyCheck'; reason: string; classifierApprovable: boolean }
  | { type: 'hook'; hookName: string; reason?: string }
  | { type: 'classifier'; classifier: string; reason: string }
  | { type: 'other'; reason: string }
  // ... several more variants
```

When a user sees a permission prompt, the message is generated from `decisionReason`. When a rule match triggers the prompt, the message names the rule and its source: "Permission rule `Bash(npm publish:*)` from shared project settings requires approval for this Bash command." The user immediately understands why they're being asked, and what to change in their settings if they want to auto-allow it.

## Updating ToolContext for Permissions

The permission pipeline needs access to the current mode and the loaded rules during every tool call. Extend `ToolContext` in `src/tools/Tool.ts` to carry this state:

```typescript
// src/tools/Tool.ts (updated)
export type ToolContext = {
  readFileState: Map<string, ReadFileRecord>
  signal: AbortSignal
  cwd: string
  setCwd: (cwd: string) => void
  permissionMode: PermissionMode
  rules: PermissionRule[]
}
```

`permissionMode` and `rules` are populated once at session start and passed through unchanged for every tool call in a turn — permission state is a snapshot, not a live reference.

## Permission Modes

Before rules, the system has a global mode that can override everything. The mode is set via the `--permission-mode` CLI flag, through the API, or by the user interactively during a session. Five modes are user-addressable:

- **`default`**: The normal operating mode. Tool calls go through the full pipeline; anything without an explicit allow rule prompts the user.
- **`acceptEdits`**: File edits within the working directory are auto-allowed. Shell commands, network requests, and actions outside the working directory still prompt.
- **`bypassPermissions`**: Skip permission prompts entirely. The model can run any tool without asking. This mode exists for non-interactive batch use, automation, and cases where the user has already reviewed the task and trusts the model completely.
- **`dontAsk`**: Convert any `ask` result to `deny`. If the pipeline would have prompted the user, it instead returns a denial with a message explaining that automatic mode is active. Useful for headless environments where interactive prompts are impossible.
- **`plan`**: A restricted mode where the model can read and search but not write. Designed for exploratory sessions where the user wants to see what the model *would* do before granting execution rights.

```typescript
const PERMISSION_MODES = [
  'acceptEdits',
  'bypassPermissions',
  'default',
  'dontAsk',
  'plan',
] as const

type PermissionMode = (typeof PERMISSION_MODES)[number]
```

The mode is stored in `ToolPermissionContext`, a frozen snapshot of all permission state that gets passed to every tool call. Because it's a snapshot rather than a live object, parallel tool calls all see the same mode even if the user changes it mid-request — permission decisions are consistent within a turn.

## Permission Rules

Rules are the user's persistent configuration. Each rule specifies a tool, optionally some tool-specific content constraint, and a behavior: `allow`, `deny`, or `ask`. Rules are stored in settings files at five possible sources, and the source determines precedence:

```typescript
type PermissionRuleSource =
  | 'policySettings'   // enterprise managed — highest precedence
  | 'flagSettings'     // --settings CLI flag
  | 'userSettings'     // ~/.claude/settings.json (global)
  | 'projectSettings'  // .claude/settings.json (shared with team)
  | 'localSettings'    // .claude/settings.local.json (gitignored)
  | 'cliArg'           // --allow-tools, --deny-tools flags
  | 'session'          // rules added during the current session

type PermissionRuleValue = {
  toolName: string
  ruleContent?: string  // e.g. "npm publish:*" in "Bash(npm publish:*)"
}

type PermissionRule = {
  source: PermissionRuleSource
  ruleBehavior: PermissionBehavior
  ruleValue: PermissionRuleValue
}
```

The settings files use a simple JSON format:

```json
{
  "permissions": {
    "allow": ["Bash(git status)", "Read", "Glob"],
    "deny":  ["Bash(rm -rf:*)"],
    "ask":   ["Bash(npm publish:*)"]
  }
}
```

The string format for rules with content is `ToolName(content)`. `Bash(npm publish:*)` means "the Bash tool when the command starts with `npm publish`". The `:*` suffix is a glob-style wildcard — it matches any command that has `npm publish` as a prefix, which catches `npm publish --dry-run`, `npm publish --tag next`, and similar variations.

Loading rules from disk is straightforward: iterate through the enabled sources in precedence order, parse the JSON, and build an array of `PermissionRule` objects. The `policySettings` and `flagSettings` sources are always included; the others can be filtered via the `--setting-sources` CLI flag for enterprise deployments that want to restrict which settings files the assistant respects.

## The Pipeline

The core function `hasPermissionsToUseToolInner` runs when a tool call arrives from the model. It evaluates a sequence of steps, each of which either resolves the decision or passes control to the next step:

**Step 1a — Deny rules.** The first thing the pipeline checks is whether any deny rule matches the tool. This happens before anything else because deny rules are unconditional. If you've configured `deny: ["Bash(rm -rf:*)"]`, that rule fires regardless of mode, regardless of what the tool's own logic says, regardless of what the user approved earlier in the session. A denial at this step returns immediately:

```typescript
const denyRule = getDenyRuleForTool(context, tool)
if (denyRule) {
  return {
    behavior: 'deny',
    decisionReason: { type: 'rule', rule: denyRule },
    message: `Permission to use ${tool.name} has been denied.`,
  }
}
```

**Step 1b — Ask rules (tool-level).** If a rule says `ask: ["Bash"]`, the entire Bash tool requires approval for every invocation. This is the nuclear option — it overrides even tool-level allow logic. The exception is a sandbox integration where the system knows the command will run in an isolated container, making interactive approval unnecessary.

**Step 1c — Tool's own permission logic.** Each tool implements a `checkPermissions` method that returns a `PermissionResult`. This is where tool-specific knowledge comes in. `FileEditTool` checks whether the file is outside the working directory. `BashTool` checks command prefix rules — whether `Bash(git push:*)` is in the allow list. `GlobTool` always returns `allow` because listing files is inherently safe.

The `checkPermissions` result can be `allow`, `deny`, `ask`, or `passthrough`. The pipeline processes `deny` immediately (step 1d). `ask` results that carry a `safetyCheck` reason (step 1g) or a content-specific `ask` rule reason (step 1f) are returned immediately too — these are the cases where explicit configuration has said "always ask for this", and that intent must be respected even in `bypassPermissions` mode.

**Step 2a — Mode bypass.** If the mode is `bypassPermissions` (or `plan` mode with bypass available), the pipeline returns `allow` unconditionally for any tool call that made it this far. This is the bypass shortcut that makes automation work.

**Step 2b — Allow rules (tool-level).** If the entire tool appears in the allow list — `allow: ["Read"]` — every invocation is auto-approved. The tool-level match requires no `ruleContent`, so it differs from content-specific rules like `Bash(git status)`.

**Step 3 — Fall through to ask.** Anything that reaches this point with `passthrough` behavior becomes `ask`. The pipeline converts `passthrough` to an `ask` decision with a message explaining what the tool wants to do and what the user needs to approve. This is what the user sees when they haven't configured a rule and the mode doesn't bypass prompts.

```typescript
// src/permissions.ts
import { getAllTools } from './tools/index.js'
import type { ToolContext } from './tools/Tool.js'

async function hasPermissionsToUseToolInner(
  tool: Tool,
  input: { [key: string]: unknown },
  context: ToolContext,
): Promise<PermissionDecision> {
  // Step 1a: Deny rules
  const denyRule = getDenyRuleForTool(context.rules, tool, 'deny')
  if (denyRule) {
    return { behavior: 'deny', decisionReason: { type: 'rule', rule: denyRule },
             message: `Permission to use ${tool.name} has been denied.` }
  }

  // Step 1b: Ask rules (tool-level)
  const askRule = getDenyRuleForTool(context.rules, tool, 'ask')
  if (askRule) {
    return { behavior: 'ask', decisionReason: { type: 'rule', rule: askRule },
             message: createPermissionRequestMessage(tool.name) }
  }

  // Step 1c: Tool's own checkPermissions
  let toolResult: PermissionResult = { behavior: 'passthrough',
                                       message: createPermissionRequestMessage(tool.name) }
  try {
    const parsedInput = tool.inputSchema.parse(input)
    toolResult = await tool.checkPermissions(parsedInput, context)
  } catch { /* log and continue */ }

  // Step 1d: Tool denied
  if (toolResult.behavior === 'deny') return toolResult

  // Step 1f: Content-specific ask rule (explicit config, bypass-immune)
  if (toolResult.behavior === 'ask' &&
      toolResult.decisionReason?.type === 'rule' &&
      toolResult.decisionReason.rule.ruleBehavior === 'ask') return toolResult

  // Step 1g: Safety check (bypass-immune)
  if (toolResult.behavior === 'ask' &&
      toolResult.decisionReason?.type === 'safetyCheck') return toolResult

  // Step 2a: Mode bypass
  if (context.permissionMode === 'bypassPermissions') {
    return { behavior: 'allow', updatedInput: toolResult.updatedInput ?? input,
             decisionReason: { type: 'mode', mode: 'bypassPermissions' } }
  }

  // Step 2b: Tool-level allow rule
  const allowRule = getAllowRuleForTool(context.rules, tool)
  if (allowRule) {
    return { behavior: 'allow', updatedInput: toolResult.updatedInput ?? input,
             decisionReason: { type: 'rule', rule: allowRule } }
  }

  // Step 3: Passthrough → ask
  return toolResult.behavior === 'passthrough'
    ? { behavior: 'ask', message: createPermissionRequestMessage(tool.name, toolResult.decisionReason) }
    : toolResult
}
```

## How Tools Implement checkPermissions

`checkPermissions` is where each tool applies its own domain knowledge. For `BashTool`, that means checking command-prefix rules: if `Bash(git status)` is in the allow list, then `git status --short` should be auto-allowed. If `Bash(npm publish:*)` is in the ask list, it overrides any more general allow rule.

```typescript
// In BashTool (src/tools/BashTool.ts)
async checkPermissions(input: BashInput, context: ToolContext): Promise<PermissionResult> {
  const command = input.command
  const { rules } = context

  // Check if any deny rule matches this specific command
  const denyRules = getRulesForTool(rules, 'Bash', 'deny')
  for (const rule of denyRules) {
    if (rule.ruleValue.ruleContent && commandMatchesPrefix(command, rule.ruleValue.ruleContent)) {
      return { behavior: 'deny', message: `Bash command denied by rule: ${rule.ruleValue.ruleContent}`,
               decisionReason: { type: 'rule', rule } }
    }
  }

  // Check safety rules (writing to .git, shell configs, etc.)
  const safetyResult = checkCommandSafety(command)
  if (safetyResult) return safetyResult

  // Check if any allow rule matches this command prefix
  const allowRules = getRulesForTool(rules, 'Bash', 'allow')
  for (const rule of allowRules) {
    if (rule.ruleValue.ruleContent && commandMatchesPrefix(command, rule.ruleValue.ruleContent)) {
      return { behavior: 'allow', decisionReason: { type: 'rule', rule } }
    }
  }

  // Check if any ask rule matches
  const askRules = getRulesForTool(rules, 'Bash', 'ask')
  for (const rule of askRules) {
    if (rule.ruleValue.ruleContent && commandMatchesPrefix(command, rule.ruleValue.ruleContent)) {
      return { behavior: 'ask', message: `Command requires approval`,
               decisionReason: { type: 'rule', rule } }
    }
  }

  return { behavior: 'passthrough', message: createPermissionRequestMessage('Bash') }
}
```

`FileEditTool` uses a different check: it validates that the file path is within the session's working directory. Files outside the working directory require explicit approval regardless of any allow rule that covers the tool. This is the "working directory boundary" safety check — the model should be able to freely edit code within the project it was given, but reaching out to modify files elsewhere on the filesystem needs human review.

```typescript
// In FileEditTool (src/tools/FileEditTool.ts)
async checkPermissions(input: FileEditInput, context: ToolContext): Promise<PermissionResult> {
  const { file_path } = input
  const cwd = context.cwd

  if (!isWithinDirectory(file_path, cwd)) {
    return {
      behavior: 'ask',
      message: `${file_path} is outside the working directory`,
      blockedPath: file_path,
      decisionReason: {
        type: 'safetyCheck',
        reason: `File is outside the working directory (${cwd})`,
        classifierApprovable: false,
      },
    }
  }

  if (isInProtectedNamespace(file_path)) {
    return {
      behavior: 'ask',
      message: `Editing files in ${getProtectedNamespace(file_path)} requires approval`,
      blockedPath: file_path,
      decisionReason: {
        type: 'safetyCheck',
        reason: 'File is in a sensitive directory',
        classifierApprovable: true,  // classifier can evaluate context
      },
    }
  }

  // In-directory file edits are allowed in acceptEdits and default modes
  return { behavior: 'allow' }
}
```

The `classifierApprovable` flag on the `safetyCheck` reason type distinguishes two categories of safety check. Some safety checks — writing to `.git/` or `.claude/` or the user's shell config — are unconditionally sensitive. The user must approve them interactively. Others, like editing a file in a vendor directory or a `.vscode/` settings file, might be entirely reasonable depending on context. When `classifierApprovable` is `true`, the auto-approval AI classifier gets a chance to evaluate the action before the user is asked.

## Safety Checks for Protected Paths

Several filesystem locations are treated as always requiring approval, regardless of mode and regardless of allow rules. The `safetyCheck` reason type is specifically bypass-immune — it triggers even in `bypassPermissions` mode — because these paths represent either the assistant's own configuration (which it shouldn't be able to silently modify) or the user's shell environment (where a bad write could break their login):

```typescript
const PROTECTED_PATTERNS = [
  /\/\.git\//,         // git internal state
  /\/\.claude\//,      // assistant configuration
  /\/\.vscode\//,      // editor settings
  /\/(\.bash_profile|\.bashrc|\.zshrc|\.profile|\.zprofile)$/,  // shell configs
  /\/\.ssh\//,         // SSH keys
]
```

When a file edit targets one of these paths, the pipeline returns `ask` with `decisionReason.type === 'safetyCheck'`. Step 1g in the pipeline catches this and returns it before the bypass check at step 2a. Even in `bypassPermissions` mode, the user sees a prompt when the model tries to modify `.claude/settings.json`.

This is a deliberate design choice: the permission system cannot be subverted by the very configuration it protects. If the model could silently modify the settings files that control its own permissions, it could grant itself unlimited access — defeating the entire purpose of the permission layer.

## Saving Decisions for the Session

When the user approves a tool call in the interactive prompt, they're given options for how durable that approval should be:

- **Allow once**: run this specific invocation; ask again next time.
- **Allow for this session**: add to session rules; survives the current conversation but not future ones.
- **Always allow in this project**: write to `.claude/settings.local.json` (gitignored).
- **Always allow**: write to `~/.claude/settings.json` (global user settings).

The same choices exist for deny. This is the `PermissionUpdate` type:

```typescript
type PermissionUpdate =
  | { type: 'addRules'; destination: PermissionUpdateDestination;
      rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'removeRules'; destination: PermissionUpdateDestination;
      rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'setMode'; destination: PermissionUpdateDestination; mode: ExternalPermissionMode }

type PermissionUpdateDestination =
  | 'userSettings' | 'projectSettings' | 'localSettings' | 'session' | 'cliArg'
```

`applyPermissionUpdates` takes the current `ToolPermissionContext` and a list of updates and returns a new context with the rules applied in memory. `persistPermissionUpdates` writes the applicable updates to the settings files on disk. Both happen when the user approves a prompt with a "save" option — the in-memory context updates immediately so subsequent tool calls in the same turn see the new rule, and the disk write ensures the rule persists for future sessions.

## The Auto Mode Classifier

The permission system has one more layer that sits above `hasPermissionsToUseToolInner`: an AI-based classifier that can auto-approve or auto-deny tool calls in `auto` mode. This is the `bypassPermissions` alternative for supervised but non-interactive use — the model can run freely, but a second AI model reviews each action before it executes.

The classifier receives a compressed transcript of the conversation so far, the pending tool call, and a prompt that explains what kinds of actions are safe to auto-approve. It returns a structured judgment:

```typescript
type ClassifierResult = {
  shouldBlock: boolean
  reason: string
  confidence: 'high' | 'medium' | 'low'
  model: string
  usage?: { inputTokens: number; outputTokens: number }
}
```

Actions the classifier auto-approves skip the user prompt. Actions it flags are shown to the user with the classifier's reasoning. Actions that would have been prompted in `default` mode but pass the classifier's check become `allow` in `auto` mode. The classifier is configured to be conservative — it blocks anything that looks irreversible, affects shared state, or involves sensitive paths — but it handles routine development work (running tests, editing source files, searching the codebase) without interrupting the user.

The classifier itself is a fast, cheap API call using a smaller model. The two-stage approach uses a lightweight fast path first and escalates to extended thinking only when confidence is low. Most tool calls resolve on the fast path; the thinking stage handles ambiguous cases like a shell command that could be reading output or deleting files depending on flags.

Denial tracking prevents the classifier from being used indefinitely when it's blocking everything. After a configurable number of consecutive denials without a success, the system falls back to user prompting — if the model is in a loop of trying actions the classifier keeps blocking, that's a signal that human judgment is needed, not more classifier calls.

## Wiring It Together

In `executeToolCall`, the permission check wraps every tool invocation:

```typescript
import { getAllTools } from './tools/index.js'
import type { ToolContext, ToolResult } from './tools/Tool.js'

async function executeToolCall(
  toolCall: { name: string; input: unknown },
  context: ToolContext,
): Promise<ToolResult> {
  const tool = getAllTools().find(t => t.name === toolCall.name)
  if (!tool) return { content: `Unknown tool: ${toolCall.name}`, isError: true }

  const parsed = tool.inputSchema.safeParse(toolCall.input)
  if (!parsed.success) {
    return { content: formatValidationError(parsed.error, toolCall.name), isError: true }
  }

  // Permission check
  const decision = await hasPermissionsToUseToolInner(tool, parsed.data, context)

  if (decision.behavior === 'deny') {
    return { content: decision.message, isError: true }
  }

  if (decision.behavior === 'ask') {
    // Show interactive prompt, wait for user response
    const userDecision = await promptForPermission(tool, parsed.data, decision, context)
    if (userDecision.behavior !== 'allow') {
      return { content: 'Permission denied by user.', isError: true }
    }
  }

  // Run the tool with potentially updated input
  const finalInput = (decision as PermissionAllowDecision).updatedInput ?? parsed.data
  return tool.call(finalInput, context)
}
```

The `updatedInput` on `PermissionAllowDecision` is subtle but important. When a tool's `checkPermissions` normalizes or validates the input — converting a relative path to absolute, expanding a glob, or stripping a dangerous flag — it can return the cleaned-up version via `updatedInput`. The `call()` function then receives the sanitized input rather than the model's raw output. The validation and the sanitization happen in one step.

By the time `call()` runs, the tool can assume it's been approved: the input has been validated by Zod (Chapter 17), the permission pipeline has approved the action, and any input transformations from `checkPermissions` have been applied. The tool's job is just to do the work.

The combination of explicit rules, global mode, tool-level knowledge, safety overrides, and an optional classifier gives you a system that's strict where it needs to be (protected paths, configured denials), permissive where the user has indicated trust (allow rules, bypass mode), and transparent about every decision it makes. The user always knows why a prompt appeared and what to configure to change that behavior permanently.
