# Chapter 23: Agent Fundamentals

A tool is a function call. You give it arguments, it does one thing, it returns a result, and the model continues its turn. An agent is something else: it gets a prompt, runs its own query loop — potentially for dozens of turns, using whatever tools it has access to — and when it finishes, its final text response becomes a tool result in the parent's conversation. The parent asked a question; the child did the work; the answer comes back as a single logical unit. That asymmetry, a whole autonomous loop collapsing into a single tool result, is what separates agents from tools.

The mechanism is `AgentTool`, a tool whose `call()` method runs an entire subordinate query loop before returning. When the model invokes `Agent` with a prompt, the tool spawns a child with its own message history, its own system prompt, its own tool pool, and its own permission mode. The child runs until it produces a final assistant message with no more tool calls, then `finalizeAgentTool` packages that final text into an `AgentToolResult` and returns it to the parent. The parent's conversation never sees the child's intermediate steps — only the summary.

## The Agent Tool Schema

The input schema that the model sees when deciding to spawn an agent has a few core fields and several gated extensions. Every invocation needs `description` — three to five words describing the task, used for progress displays and notifications — and `prompt`, the instruction the child agent will work from. The `subagent_type` field selects which agent definition to use; omitting it when the fork experiment is active triggers an implicit fork of the parent's full conversation context instead of loading a named agent. `model` is an optional alias (`sonnet`, `opus`, `haiku`) that overrides whatever model the agent definition specifies. `run_in_background` launches the agent asynchronously, returning an `async_launched` result immediately while the child continues working in a separate task.

Beyond the base fields, the full schema adds multi-agent parameters. `name` makes the spawned agent addressable via `SendMessage` while it's running — only meaningful when `team_name` is also set to place the agent in a named team. `isolation` accepts `"worktree"` to give the child an isolated git working copy so its file changes can't interfere with the parent's filesystem. The `cwd` field (ant-only) overrides the working directory for all filesystem and shell operations within the spawned agent.

The schema trims itself before the model sees it. When background tasks are disabled via `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`, `run_in_background` is stripped via `.omit()`. When the fork experiment gate is off, `cwd` disappears. This is dead code elimination at the schema level — the model never sees parameters it can't usefully invoke.

## Agent Definitions

Every named agent the tool can spawn is described by an `AgentDefinition`, which comes in three flavors. `BuiltInAgentDefinition` objects ship in the binary with a `getSystemPrompt` that takes a `toolUseContext` parameter for dynamic content. `CustomAgentDefinition` objects are parsed from Markdown files on disk, with `getSystemPrompt` as a closure over the parsed content. `PluginAgentDefinition` is structurally identical to custom but carries a `plugin` field recording which plugin contributed it.

All three share `BaseAgentDefinition`, a wide type with every field an agent might need. `agentType` is the unique identifier — what the model puts in `subagent_type`. `whenToUse` is the description shown in the tool's prompt so the model can choose the right agent for a task. `tools` is an optional allowlist: `['*']` or `undefined` means all available tools; an explicit list like `[BASH_TOOL_NAME, GREP_TOOL_NAME]` restricts the child to exactly those. `disallowedTools` subtracts from whatever the allowlist resolved to. `permissionMode` lets an agent run in `"plan"` mode requiring human approval of each action, or `"bubble"` to surface permission prompts up to the parent terminal. `maxTurns` caps the query loop. `background: true` forces all spawns of this agent to be asynchronous regardless of how the parent calls it. `isolation: 'worktree'` makes every spawn of this agent run in its own git worktree automatically.

The `memory` field is one of `'user'`, `'project'`, or `'local'`, attaching a persistent memory file to the agent's system prompt. When memory is enabled, `loadAgentMemoryPrompt` appends the file's contents to the system prompt at call time, and the tool injector automatically adds Write, Edit, and Read tools to the agent's pool so it can update its own memory while working.

Custom agents are loaded by `getAgentDefinitionsWithOverrides`, a memoized async function that reads from `agents/` subdirectories across managed, user, and project settings using the same `loadMarkdownFilesForSubdir` that loads CLAUDE.md files. Each Markdown file becomes one `CustomAgentDefinition` via `parseAgentFromMarkdown`. The `name` frontmatter field becomes `agentType`; `description` becomes `whenToUse`. Invalid files where `name` is absent are silently skipped; files that look like agent definitions but fail validation get logged. Plugin agents from `loadPluginAgents` run concurrently with disk loading. When all sources are in, `getActiveAgentsFromList` deduplicates by `agentType` across source groups, with `policySettings` winning over `userSettings` winning over `projectSettings` winning over `built-in`:

```typescript
const agentGroups = [
  builtInAgents,
  pluginAgents,
  userAgents,
  projectAgents,
  flagAgents,
  managedAgents,
]
const agentMap = new Map<string, AgentDefinition>()
for (const groups of agentGroups) {
  for (const agent of groups) {
    agentMap.set(agent.agentType, agent)  // later entries win
  }
}
```

The built-in agents are assembled in `getBuiltInAgents`. In normal operation these are `general-purpose`, `statusline-setup`, `Explore`, `Plan`, and `claude-code-guide`. The `GENERAL_PURPOSE_AGENT` has `tools: ['*']` — full access — and an instruction-set system prompt that asks the agent to return a concise report rather than addressing the user directly, since its output will be relayed by the parent. The `EXPLORE_AGENT` specifies a `disallowedTools` array that excludes `AgentTool`, `FileEditTool`, `FileWriteTool`, and `NotebookEditTool`, enforcing read-only operation at the tool layer rather than trusting the system prompt alone to prevent writes. Its `model` field is `'haiku'` for external users and `'inherit'` for internal deployments where a GrowthBook gate may select a different model. It also sets `omitClaudeMd: true`, dropping the project's CLAUDE.md hierarchy from the system prompt — a read-only search agent doesn't need commit message conventions or lint rules, and the savings add up across millions of invocations per week.

## Tool Filtering for Agents

Before `runAgent` hands the tool pool to a child, `filterToolsForAgent` applies the agent-appropriate restriction sets. The base layer is `ALL_AGENT_DISALLOWED_TOOLS`: a set that always excludes `TaskOutput`, `EnterPlanMode`, `ExitPlanMode`, `AskUserQuestion`, and `TaskStop` regardless of what the agent definition requests. These tools exist for the main thread's session management and cannot safely be called from inside a child's loop. `AgentTool` itself is also in this set except for internal deployments where nested agents are explicitly enabled.

Custom agents get an additional restriction layer via `CUSTOM_AGENT_DISALLOWED_TOOLS`, which in the current code extends `ALL_AGENT_DISALLOWED_TOOLS` with no additional entries but exists as a distinct set so policy changes can diverge from the built-in baseline without affecting both.

Async agents — those launched with `run_in_background: true` or an agent definition that sets `background: true` — have their tool pool further constrained to `ASYNC_AGENT_ALLOWED_TOOLS`. This set is explicit: `FileRead`, `WebSearch`, `TodoWrite`, `Grep`, `WebFetch`, `Glob`, shell tools, `FileEdit`, `FileWrite`, `NotebookEdit`, `SkillTool`, and a handful of others. Tools that require interactive UI, live terminal access, or main-thread state are excluded entirely. The rationale is captured in the source comments: async agents run in background tasks where there's no terminal to prompt the user and no main-thread state to coordinate against.

The filter function contains one deliberate exception for in-process teammates: when `isInProcessTeammate()` is true and agent swarms are enabled, `AgentTool` and the task coordination tools (`TaskCreate`, `TaskGet`, `TaskList`, `TaskUpdate`, `SendMessage`) pass through the async filter. In-process teammates share a terminal with the parent and can coordinate via a shared task list, so the restrictions that apply to isolated background agents don't apply to them.

After the base filter, `resolveAgentTools` applies the agent definition's own `tools` allowlist and `disallowedTools` list. An explicit `tools` array like `[BASH_TOOL_NAME, GREP_TOOL_NAME]` shrinks the available pool to exactly those two entries from the filtered set. A wildcard (`['*']` or `undefined`) skips this step. Entries in `disallowedTools` are subtracted last. The function also handles a special case for `Agent(worker,researcher)` syntax, where the parenthetical content of an agent tool spec is parsed as a comma-separated list of allowed agent types — so a child agent's ability to further delegate can itself be constrained to specific named types.

## Context Sharing

What context does a child agent start with? For a fresh spawn, `runAgent` builds an empty message history and constructs a new system prompt from the agent definition's `getSystemPrompt`. The child knows nothing about the parent's conversation — it has the task prompt in its first user turn and that's it. The parent's file state cache is not shared; a fresh `createFileStateCacheWithSizeLimit` starts clean.

The fork path is different. When `forkContextMessages` is provided to `runAgent`, the child starts with the parent's full message history prepended to its own prompt. For the fork experiment specifically, `buildForkedMessages` constructs this handoff carefully. It takes the parent's last assistant message — the one that triggered the fork, containing all the `tool_use` blocks — and builds a single synthetic user reply where every tool use gets an identical placeholder result (`'Fork started — processing in background'`). Then it appends the per-child directive as a text block. The result is a message history that looks like the parent completed all tool calls before handing off:

```
[...parent history, assistant(all_tool_uses), user(placeholder_results..., directive)]
```

The placeholder text is constant across all fork children specifically to maximize prompt cache hits. The API cache key includes the full message history, so if two fork children differ only in their final directive text block, they share the cache for everything up to that block. Hundreds of fork children from the same parent turn hit the cache for all but the last few tokens.

When the fork runs in an isolated worktree, `buildWorktreeNotice` prepends a message explaining that the child is working in a git worktree at a different path, that paths in the inherited context should be translated to the worktree root, and that its changes are isolated and won't affect the parent.

The `CacheSafeParams` type captures everything that must be identical between parent and child API requests to share cache entries: system prompt bytes, user context, system context, the full `toolUseContext`, and the fork context messages. `saveCacheSafeParams` writes these to a module-level slot after each turn so post-turn forks — periodic summaries, background work — can share the main loop's cache without explicit parameter threading.

## Permission Modes and Async Lifecycles

A spawned agent inherits the parent's permission context but can override it. `agentGetAppState` in `runAgent` is the adapter that intercepts all state reads within the child loop. When the agent definition declares a `permissionMode`, that mode replaces the parent's — unless the parent is in `bypassPermissions` or `acceptEdits`, which always take precedence. When the agent is async, `shouldAvoidPermissionPrompts` is set to true so the tool layer auto-denies any prompt that would normally pop a dialog; background agents cannot wait for human input. The exception is `permissionMode: 'bubble'`, which routes permission dialogs back to the parent terminal and leaves `shouldAvoidPrompts` false.

The `allowedTools` parameter threads permission rules directly into the child's session allow list, replacing the session-level rules (but preserving the CLI-level `--allowedTools` rules so SDK consumers' explicit permissions propagate through). When a skill defines `allowed-tools` in its frontmatter, those patterns become the `allowedTools` passed to `runAgent` — the child gets exactly the permissions the skill declared and nothing more.

Synchronous agents run inline: the parent's tool call is blocked while the child's query loop runs to completion, and the final result returns directly as the tool call's return value. Asynchronous agents start a background task via `registerAsyncAgent`, return an `async_launched` result immediately with the task ID and an output file path, and the child's loop continues in a floating async context. `runAsyncAgentLifecycle` drives this background execution — it iterates the child's message stream, appending each message to both the in-memory task store and a disk transcript, computing progress metrics via a `ProgressTracker`, and ultimately calling `completeAsyncAgent` or `failAsyncAgent` depending on the outcome. When the child finishes, `enqueueAgentNotification` fires a notification that the main terminal can surface to the user.

The partial-result mechanism in `extractPartialResult` scans backward through the accumulated messages for the last assistant message with text content, returning it as the result when the agent is killed mid-run. A background agent that gets stopped via `TaskStop` still returns whatever answer it had assembled before the abort signal fired.

## Writing a Custom Agent

A project-local agent lives in `.claude/agents/researcher.md` and follows the same frontmatter format as other CLAUDE.md-hierarchy files:

```markdown
---
name: researcher
description: >
  Deep research agent for investigating APIs, documentation, and external sources.
  Use when the task requires web searches, reading multiple documentation pages,
  or synthesizing information from external sources.
tools:
  - WebSearch
  - WebFetch
  - Read
  - Glob
model: sonnet
maxTurns: 30
---

You are a research specialist. Your job is to find accurate, current information
from external sources and synthesize it into a clear summary.

When given a research task:
1. Start with targeted web searches to understand the topic
2. Follow the most relevant links for detail
3. Cross-reference claims across at least two sources
4. Return a structured summary with sources cited

Report findings as facts, not recommendations. The caller will interpret
results and decide next steps.
```

The `name` and `description` fields are the two required fields. `description` becomes the `whenToUse` text the parent model reads when deciding which agent to spawn — it should be specific enough to distinguish this agent from others with overlapping capability. The `tools` list constrains the child to only these tools from the available pool; leaving it out gives full access. `maxTurns: 30` prevents runaway loops if the research task grows unexpectedly.

User-level agents in `~/.claude/agents/` follow the same format and apply across all projects. The deduplication rule means a project-local agent with the same `name` as a user-level one shadows it for that project, which is the same precedence logic as permission rules and CLAUDE.md — more specific context wins.

The interplay between `AgentDefinition.tools`, the filtered base pool, and the `allowedTools` session permission layer is the access control model for multi-agent work. A custom agent that declares `tools: [Bash]` gets Bash, provided Bash hasn't been stripped by the async filter or a parent deny rule. An agent definition that uses capabilities beyond what it declares will fail at invocation time with an error from `resolveAgentTools` listing the invalid tool names. The explicit declaration is documentation, permission scoping, and validation in one field.
