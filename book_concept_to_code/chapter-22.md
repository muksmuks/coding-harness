# Chapter 22: The Skills System

Tools do things — read files, run commands, search code. Skills *describe* things: a complete workflow that the model should follow when invoked. A skill is a Markdown document with YAML frontmatter that becomes a slash command. When the user types `/commit`, the skill's prompt becomes the user turn in a new API request, and the model reads the instructions and executes the workflow step by step. No TypeScript code in the skill itself, no compiled handlers, just structured prose that guides the model's behavior.

This is the key distinction from tools. A tool is a narrow capability — `FileEditTool.call()` does exactly one thing and returns a result. A skill is a multi-step workflow: gather the diff, write a commit message that matches the project's style, stage the files, commit with attribution. The model uses the tools it already has to complete each step; the skill just provides the procedure.

## The SKILL.md Format

Skills live in directories, not files. A skill named `commit` sits in `commit/SKILL.md` inside a `skills/` directory. The directory structure matters because skills can reference supporting files (examples, templates, data) that live alongside `SKILL.md` and are accessible through the `${CLAUDE_SKILL_DIR}` variable.

The file begins with YAML frontmatter and continues with Markdown prose:

```markdown
---
name: commit
description: Create a well-formed git commit for the current changes
argument-hint: "[message hint]"
arguments: hint
allowed-tools:
  - Bash(git:*)
  - Bash(git diff:*)
  - Bash(git log:*)
  - Bash(git add:*)
  - Bash(git commit:*)
when_to_use: >
  Use when the user wants to commit their changes. Examples: 'commit my
  changes', 'create a commit', 'git commit'.
---

# Git Commit Workflow

Create a commit for the current working tree changes.

## Steps

### 1. Inspect the changes

Run `git diff HEAD` to see what's changed. If nothing is staged, stage everything
with `git add -A` first (unless the user specified particular files).

**Success criteria**: You have a clear picture of what the commit will contain.

### 2. Check recent commit style

Run `git log --max-count=5 --format=%s` to see the last five commit subjects.
Infer whether the project uses conventional commits, imperative mood, or another
convention.

**Success criteria**: You know the commit message style this project uses.

### 3. Write the commit message

Compose a commit message that:
- Follows the style you observed
- Summarizes *why* the change was made, not just *what* changed
- Is 72 characters or fewer on the first line

If `$hint` was provided, use it as a starting point or constraint.

### 4. Commit

```
git commit -m "$(cat <<'EOF'
<your message here>

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

**Success criteria**: `git log -1 --format=%s` shows your commit message.
```

The frontmatter fields control how the skill is discovered, invoked, and executed.

## Frontmatter Fields

`parseSkillFrontmatterFields` extracts and validates every field from the frontmatter:

**`name`** overrides the directory name as the command name. Usually omitted — the directory name is the canonical name and is used as the command identifier for namespacing and tab-completion.

**`description`** is what the model sees when deciding whether to invoke the skill. If absent, the loader extracts the first non-heading paragraph of the Markdown body using `extractDescriptionFromMarkdown`. A good description is one or two sentences that a user would recognize as the skill's purpose.

**`argument-hint`** is the completion hint shown in the UI after the command name: `/commit [message hint]`. It's purely cosmetic — it tells the user what arguments the skill accepts.

**`arguments`** declares named parameters. `arguments: hint` makes `$hint` available in the prompt body. `arguments: owner repo` declares two named params that map to the first and second shell-parsed tokens. The argument names feed into `substituteArguments`, which handles the actual replacement.

**`allowed-tools`** is the minimum permission set for this skill. The patterns follow the same format as permission rules from Chapter 18 — `Bash(git:*)` allows git commands without opening the entire Bash tool. When the skill runs, the session's tool permissions are temporarily expanded to include these patterns. This is the mechanism that makes skills self-contained: a skill that only needs git operations can declare exactly that, and the user doesn't have to pre-approve every git subcommand.

**`when_to_use`** is the field that enables auto-invocation. The query engine reads all loaded skills' `when_to_use` fields and can decide that the user's message matches a skill's trigger description — at which point it prepends the skill's prompt to the turn before sending to the model. A good `when_to_use` field starts with "Use when..." and includes concrete example phrases the user might type.

**`context`** can be `fork` to run the skill as a sub-agent rather than inline. Fork mode spawns a new agent with its own conversation context, then reports the result back to the main conversation. Inline mode (the default) runs within the current conversation, which means the model has access to the conversation history while executing the skill.

**`model`** pins the skill to a specific model, useful when a skill needs extended thinking or a particular capability. `model: inherit` (the default) uses whatever model the current session is using.

**`hooks`** embeds hook definitions directly in the skill, activated only while the skill is running. A skill can define a `PreToolUse` hook that validates bash commands before execution without affecting the broader session's hook configuration.

## Loading Skills from Disk

Skills are loaded from three sources in precedence order: managed (enterprise policy), user (`~/.claude/skills/`), and project (`.claude/skills/` traversing up to the home directory). The `getSkillDirCommands` function runs all sources in parallel and deduplicates by resolved file path:

```typescript
const [managedSkills, userSkills, projectSkillsNested, legacyCommands] =
  await Promise.all([
    loadSkillsFromSkillsDir(managedSkillsDir, 'policySettings'),
    loadSkillsFromSkillsDir(userSkillsDir, 'userSettings'),
    Promise.all(projectSkillsDirs.map(dir => loadSkillsFromSkillsDir(dir, 'projectSettings'))),
    loadSkillsFromCommandsDir(cwd),
  ])
```

Each `loadSkillsFromSkillsDir` call reads the directory, finds subdirectories, and looks for `SKILL.md` inside each. A subdirectory without `SKILL.md` is skipped — the skills directory only supports the directory format, not loose `.md` files. Each found skill goes through `parseFrontmatter` and `parseSkillFrontmatterFields` before being assembled into a `Command` object via `createSkillCommand`.

Deduplication uses `realpath` to compare canonical paths rather than string comparison. A skill that appears via both a direct path and a symlink is loaded once. The source with higher precedence (managed > user > project) wins, and the duplicates are silently dropped with a debug log. This matters in monorepo setups where multiple project roots may point to the same shared `.claude/` directory.

Conditional skills — those with a `paths` frontmatter field — are a special case. A skill with `paths: ["src/**/*.ts"]` is only activated when the user has recently touched a TypeScript file. Conditional skills go into a separate registry and are not included in the standard skill list until a matching file is accessed. This prevents rarely-relevant skills from cluttering the command list and consuming context window for users who haven't touched the matching files.

## Argument Substitution

When the user invokes `/commit "fix: handle null case"`, the string `"fix: handle null case"` is the arguments string. `substituteArguments` handles the mapping from that string to the placeholders in the skill body:

```typescript
export function substituteArguments(
  content: string,
  args: string | undefined,
  appendIfNoPlaceholder = true,
  argumentNames: string[] = [],
): string {
  if (args === undefined || args === null) return content

  const parsedArgs = parseArguments(args)  // shell-quote parsing

  // Named arguments: $hint → parsedArgs[0], $repo → parsedArgs[1], etc.
  for (let i = 0; i < argumentNames.length; i++) {
    const name = argumentNames[i]!
    content = content.replace(
      new RegExp(`\\$${name}(?![\\[\\w])`, 'g'),
      parsedArgs[i] ?? '',
    )
  }

  // Indexed: $ARGUMENTS[0], $ARGUMENTS[1], $0, $1
  content = content.replace(/\$ARGUMENTS\[(\d+)\]/g, (_, idx) => parsedArgs[parseInt(idx)] ?? '')
  content = content.replace(/\$(\d+)(?!\w)/g, (_, idx) => parsedArgs[parseInt(idx)] ?? '')

  // Full string: $ARGUMENTS
  content = content.replaceAll('$ARGUMENTS', args)

  // No placeholder found: append the arguments
  if (content === originalContent && appendIfNoPlaceholder && args) {
    content = content + `\n\nARGUMENTS: ${args}`
  }

  return content
}
```

The `appendIfNoPlaceholder` behavior is what makes simple skills work without declared placeholders. A skill that just contains prose instructions gets the user's arguments appended at the bottom as `ARGUMENTS: <the args>`. The model reads this and applies the arguments contextually. Only skills that need precise argument placement declare named placeholders.

Argument parsing uses shell-quote rules rather than simple whitespace splitting. `/commit "fix: handle null"` produces `["fix: handle null"]` as a single argument — the quotes are consumed, not passed to the model. This matches how users expect shell-like command arguments to behave.

## Inline Shell Execution in Prompts

Skills can embed shell commands that run when the skill is invoked, with the output interpolated into the prompt before the model sees it. The syntax is backtick-prefixed code fences:

```markdown
## Current branch context

```!
git log --max-count=3 --format="%h %s" HEAD
```
```

The three-backtick block with `!` prefix is evaluated by `executeShellCommandsInPrompt` before the prompt reaches the model. The output replaces the block, so the model sees the actual commit history rather than a shell command instruction. This is how skills can include dynamic context — recent commits, file lists, environment state — without requiring the model to issue a tool call first.

The expansion runs with the `allowed-tools` permissions in effect, so a skill that declares `Bash(git log:*)` can execute `git log` in its prompt preamble. Inline execution is blocked for MCP-sourced skills because those skills come from untrusted external servers and cannot be permitted to execute arbitrary code during prompt construction.

`${CLAUDE_SKILL_DIR}` substitution happens before shell execution. A skill that ships a Python script as a supporting file can reference it as `${CLAUDE_SKILL_DIR}/helper.py` in its prompt body, and the path resolves correctly regardless of where the user installed the skill.

## Bundled Skills

Not all skills live on disk. Bundled skills are registered programmatically at startup using `registerBundledSkill`, which adds a `Command` directly to the in-memory registry without any file:

```typescript
type BundledSkillDefinition = {
  name: string
  description: string
  aliases?: string[]
  whenToUse?: string
  argumentHint?: string
  allowedTools?: string[]
  model?: string
  context?: 'inline' | 'fork'
  files?: Record<string, string>
  getPromptForCommand: (args: string, context: ToolUseContext) => Promise<ContentBlockParam[]>
}

export function registerBundledSkill(definition: BundledSkillDefinition): void {
  // ... assemble into Command and push to bundledSkills registry
}
```

`getPromptForCommand` is a function rather than a static string, enabling dynamic prompts. The `skillify` skill (which generates a new skill from the current session) uses `getPromptForCommand` to embed the session memory and recent messages into the prompt at invocation time — this would be impossible with a static SKILL.md.

The `files` field allows bundled skills to ship supporting files that are extracted to disk on first invocation. Extraction writes each file with `O_EXCL | O_NOFOLLOW` flags — exclusive create, no symlink following — to prevent a timing attack where an attacker creates the skill directory before extraction. The files land in a per-process nonce directory (`getBundledSkillsRoot()` includes a random component), making the path unguessable to race attackers. Once extracted, subsequent invocations use the cached files rather than re-extracting.

## The Command Type

Both skills and other slash commands share the `Command` type, which has two variants: `type: 'prompt'` for skills and `type: 'local'` for commands that run without a model invocation. The `PromptCommand` variant is what skills produce:

```typescript
type PromptCommand = {
  type: 'prompt'
  name: string
  description: string
  hasUserSpecifiedDescription: boolean
  allowedTools: string[]
  argumentHint?: string
  argNames?: string[]
  whenToUse?: string
  model?: string
  disableModelInvocation: boolean
  userInvocable: boolean
  context?: 'inline' | 'fork'
  agent?: string
  paths?: string[]
  hooks?: HooksSettings
  source: SettingSource | 'bundled' | 'mcp' | 'plugin'
  loadedFrom: LoadedFrom
  skillRoot?: string
  progressMessage: string
  isHidden: boolean
  contentLength: number
  getPromptForCommand(args: string, context: ToolUseContext): Promise<ContentBlockParam[]>
}
```

`getPromptForCommand` is the key method. When the user invokes the skill, the query engine calls this method with the user's arguments and the current tool context. It returns `ContentBlockParam[]` — the same content block array the API uses for message content. This lets skills include images, documents, and other media alongside text, not just plain strings.

`disableModelInvocation` is the flag for skills that should execute a local function rather than invoking the API. A skill with this flag set runs `getPromptForCommand` but its result is treated as the output directly, not as a prompt sent to the model. This is used for commands that need to display information without AI involvement, like `/clear` or `/status`.

## Putting It Together: Writing a Skill

The `/commit` skill at the top of this chapter demonstrates the full pattern. The frontmatter declares the minimum tool permissions needed — only git subcommands, using the `Bash(git:*)` prefix pattern. The `when_to_use` field enables automatic invocation when the user says anything that sounds like wanting to commit. The `arguments` field declares one optional parameter — a hint that guides the commit message — while the `appendIfNoPlaceholder` behavior handles the case where the user invokes `/commit` without arguments.

The body is structured prose rather than code. Each step has a clear success criterion — a verifiable condition the model can check before moving on. The heredoc pattern for the commit message ensures the Co-Authored-By trailer (Chapter 15) lands correctly regardless of message length or embedded quotes.

To add this skill to a project, create `.claude/skills/commit/SKILL.md` with the frontmatter and body. The loader finds it on the next restart, and `/commit` appears in the command list alongside the built-in commands. The skill's `allowed-tools` field means the user only needs to approve the git permission set once — subsequent invocations within the same session use the cached approval.

A personal skill lives at `~/.claude/skills/commit/SKILL.md` and follows the user across all repositories. A managed skill at the path configured in enterprise policy applies to all users in a deployment. The same SKILL.md format works at all three levels; only the directory determines the scope.
