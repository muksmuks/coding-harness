# Chapter 15: Git Integration

Git is the connective tissue of software development. Almost everything a coding assistant does — reading code, editing files, running tests — eventually produces changes that need to be committed, reviewed, or compared to what came before. Adding native git support turns your assistant from a code editor into a development partner that understands the repository's history and can act within it.

The approach in this chapter is not to build a "GitTool" as a single monolithic tool. Git has subcommands — `status`, `diff`, `log`, `commit`, `branch` — and each is a distinct operation with its own output format and use case. Instead, you'll build a thin git execution layer and let the `BashTool` handle most git operations naturally, while adding two specific integrations that need first-class treatment: repository discovery (so all tools know whether they're inside a git repo) and commit attribution (so the model's contributions are tagged in the git history).

By the end of this chapter, the assistant can inspect and commit changes, and every commit it authors includes a `Co-Authored-By` trailer that honestly attributes the work.

## Git as a Child Process

The fundamental primitive is `execFile('git', args)`. Git ships on every developer machine and produces well-structured output across all its subcommands. You don't need a git library — the CLI is stable, cross-platform, and already handles all edge cases around encoding, binary files, and repository state.

```typescript
// src/utils/git.ts
import { execFile } from 'child_process'
import { promisify } from 'util'
import { statSync } from 'fs'
import { dirname, join, resolve, sep } from 'path'

const execFileAsync = promisify(execFile)

const GIT_TIMEOUT_MS = 10_000

export async function git(
  args: string[],
  cwd?: string,
): Promise<{ stdout: string; stderr: string; exitCode: number }> {
  try {
    const { stdout, stderr } = await execFileAsync(
      'git',
      ['--no-optional-locks', ...args],
      {
        cwd: cwd ?? process.cwd(),
        timeout: GIT_TIMEOUT_MS,
        maxBuffer: 10 * 1024 * 1024,  // 10 MB
        env: {
          ...process.env,
          // Disable pager so output comes back as plain text, not TTY
          GIT_PAGER: 'cat',
          // Consistent output regardless of user's locale
          LC_ALL: 'C',
        },
      },
    )
    return { stdout, stderr, exitCode: 0 }
  } catch (e: unknown) {
    const err = e as NodeJS.ErrnoException & {
      stdout?: string
      stderr?: string
      code?: number
    }
    return {
      stdout: err.stdout ?? '',
      stderr: err.stderr ?? '',
      exitCode: typeof err.code === 'number' ? err.code : 1,
    }
  }
}
```

The `--no-optional-locks` flag prevents git from acquiring optional file locks (like the `index.lock` it takes during certain operations). Without it, concurrent git calls from parallel tool invocations can block each other. The `GIT_PAGER=cat` environment variable is essential: without it, git spawns a pager (typically `less`) for long output, which blocks indefinitely waiting for terminal input that never comes in a non-interactive context.

`LC_ALL=C` ensures git's output uses the POSIX locale. Without it, error messages, date formats, and some status text vary by the user's locale. Parsing git output becomes fragile if "modified" appears as "modifié" on a French-locale machine.

## Finding the Git Root

Before issuing any git command, you need to know whether the current directory is inside a git repository, and if so, where its root is. Git stores its metadata in a `.git` directory (or `.git` file for worktrees) at the repository root.

The naive implementation — running `git rev-parse --show-toplevel` — works but is slow: it spawns a process on every call. A faster approach is a synchronous directory walk, which is O(depth) filesystem operations and doesn't require a subprocess:

```typescript
export function findGitRoot(startPath: string): string | null {
  let current = resolve(startPath)
  const root = current.substring(0, current.indexOf(sep) + 1) || sep

  while (current !== root) {
    try {
      const gitPath = join(current, '.git')
      const stat = statSync(gitPath)
      // .git is a directory for normal repos, a file for worktrees/submodules
      if (stat.isDirectory() || stat.isFile()) {
        return current
      }
    } catch {
      // .git doesn't exist at this level, keep walking up
    }
    const parent = dirname(current)
    if (parent === current) break  // reached filesystem root
    current = parent
  }

  return null
}
```

Memoize this function on the input path — most calls during a session start from the same working directory, and the result doesn't change unless the user creates or deletes a `.git` directory (which never happens during normal assistant use):

```typescript
const gitRootCache = new Map<string, string | null>()

export function findGitRootCached(startPath: string): string | null {
  if (gitRootCache.has(startPath)) {
    return gitRootCache.get(startPath)!
  }
  const result = findGitRoot(startPath)
  gitRootCache.set(startPath, result)
  return result
}

export async function isInGitRepo(cwd?: string): Promise<boolean> {
  return findGitRootCached(cwd ?? process.cwd()) !== null
}
```

## Repository Status

`git status --porcelain=v1` produces machine-readable output: a two-character status code followed by the filename, one file per line. The first character is the index (staged) status, the second is the working tree status. `M` is modified, `A` is added, `D` is deleted, `?` means untracked.

```typescript
export type FileStatus = {
  path: string
  staged: string    // index status character
  unstaged: string  // working tree status character
}

export async function getStatus(cwd?: string): Promise<FileStatus[]> {
  const { stdout, exitCode } = await git(
    ['status', '--porcelain=v1', '--untracked-files=normal'],
    cwd,
  )

  if (exitCode !== 0) return []

  return stdout
    .split('\n')
    .filter(Boolean)
    .map(line => ({
      staged: line[0] ?? ' ',
      unstaged: line[1] ?? ' ',
      // Status output uses ' M path' or 'MM path' — path starts at index 3
      path: line.slice(3).trim(),
    }))
}
```

The `--porcelain=v1` flag is important for a different reason than `--no-optional-locks`: it guarantees a stable, machine-readable output format that won't change across git versions. The default `git status` output is designed for human reading and varies with terminal width, color settings, and git version. Never parse that for programmatic use.

## Diffs

`git diff` has three main forms your assistant needs:

```typescript
// What's changed but not staged (working tree vs index)
export async function getDiffUnstaged(cwd?: string): Promise<string> {
  const { stdout } = await git(['diff', '--no-color'], cwd)
  return stdout
}

// What's staged but not committed (index vs HEAD)
export async function getDiffStaged(cwd?: string): Promise<string> {
  const { stdout } = await git(['diff', '--cached', '--no-color'], cwd)
  return stdout
}

// What changed between HEAD and the working tree (everything)
export async function getDiffHead(cwd?: string): Promise<string> {
  const { stdout } = await git(['diff', 'HEAD', '--no-color'], cwd)
  return stdout
}
```

`--no-color` strips ANSI escape codes from the output. Without it, diff output includes terminal color codes that pollute the text content the model receives.

For large diffs, the raw unified diff format consumes a lot of context window. When you only need a summary, `--stat` gives a compact one-line-per-file view:

```typescript
export async function getDiffStat(cwd?: string): Promise<string> {
  const { stdout } = await git(
    ['diff', 'HEAD', '--stat', '--no-color'],
    cwd,
  )
  return stdout
}
```

The output looks like:
```
 src/api.ts     | 12 +++++++-----
 src/types.ts   |  3 +++
 2 files changed, 15 insertions(+), 5 deletions(-)
```

This is what the model should read first before requesting the full diff — it gives the shape of the change without consuming the whole context.

## Staging and Committing

Both staging and committing are best handled through the `BashTool` rather than a dedicated API, because they benefit from the safety instructions in the bash tool's system prompt (don't skip hooks, don't force push, don't commit unasked). But you need two helpers for the commit message workflow.

Getting the current branch name for context:

```typescript
export async function getCurrentBranch(cwd?: string): Promise<string | null> {
  const { stdout, exitCode } = await git(
    ['rev-parse', '--abbrev-ref', 'HEAD'],
    cwd,
  )
  if (exitCode !== 0) return null
  return stdout.trim()
}
```

Getting recent commit messages so the model can match the repository's style:

```typescript
export async function getRecentCommits(
  n: number = 5,
  cwd?: string,
): Promise<string[]> {
  const { stdout, exitCode } = await git(
    ['log', `--max-count=${n}`, '--format=%s', '--no-merges'],
    cwd,
  )
  if (exitCode !== 0) return []
  return stdout.split('\n').filter(Boolean)
}
```

`--format=%s` extracts just the subject line (first line) of each commit message. Giving the model five recent subjects lets it infer whether the project uses conventional commits (`feat: add login`, `fix: handle null case`), imperative mood (`Add login`, `Fix null case`), or some other convention.

## The Attribution Trailer

When the model authors a commit, the commit message should honestly reflect that an AI contributed to the work. You can do this using a `Co-Authored-By` git trailer:

```
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

Git trailers are key-value pairs in the last paragraph of a commit message body, separated from the body by a blank line. Tools like GitHub, GitLab, and `git log --format` understand them. The `Co-Authored-By` trailer in particular is recognized by GitHub and shown in the commit UI as a co-author.

```typescript
// src/utils/attribution.ts
import { getModel } from './model.js'

export type AttributionTexts = {
  commit: string  // Co-Authored-By trailer for git commits
  pr: string      // Footer text for pull request descriptions
}

export function getAttributionTexts(): AttributionTexts {
  const model = getModel()
  const modelName = formatModelName(model)

  return {
    commit: `Co-Authored-By: ${modelName} <noreply@anthropic.com>`,
    pr: `🤖 Generated with AI assistance`,
  }
}

function formatModelName(model: string): string {
  // Map model IDs to human-readable names
  const names: Record<string, string> = {
    'claude-sonnet-4-6': 'Claude Sonnet 4.6',
    'claude-opus-4-6': 'Claude Opus 4.6',
    'claude-haiku-4-5': 'Claude Haiku 4.5',
  }
  return names[model] ?? 'Claude'
}
```

The commit workflow that the model follows, as described in the BashTool's system prompt, puts the attribution at the end of the commit message body:

```
git commit -m "$(cat <<'EOF'
Add rate limiting to the API layer

Implements token bucket algorithm per endpoint.
Configurable via environment variables.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

The heredoc syntax ensures the commit message is passed as a literal multi-line string without shell interpretation of embedded quotes or special characters. The attribution appears as a proper git trailer on its own line at the end of the message body.

## Injecting Git Context at Session Start

The most useful thing you can do with the git layer is inject repository context into the system prompt automatically. When the assistant starts in a git repository, it should know:

- What branch it's on
- How many files have uncommitted changes
- What the most recent commits look like

```typescript
// src/context.ts
import {
  findGitRootCached,
  getCurrentBranch,
  getStatus,
  getRecentCommits,
} from './utils/git.js'

export async function buildGitContext(cwd: string): Promise<string | null> {
  const gitRoot = findGitRootCached(cwd)
  if (!gitRoot) return null

  const [branch, status, commits] = await Promise.all([
    getCurrentBranch(cwd),
    getStatus(cwd),
    getRecentCommits(3, cwd),
  ])

  const parts: string[] = []

  if (branch) {
    parts.push(`Current branch: ${branch}`)
  }

  const modified = status.filter(f => f.staged !== ' ' || f.unstaged !== ' ')
  if (modified.length > 0) {
    parts.push(`${modified.length} file(s) with uncommitted changes`)
  }

  if (commits.length > 0) {
    parts.push(`Recent commits:\n${commits.map(c => `  - ${c}`).join('\n')}`)
  }

  return parts.join('\n')
}
```

Add this to the system prompt construction in your `QueryEngine`. Pass `this.config.cwd` (the working directory set when the engine is created):

```typescript
// In QueryEngine setup
const gitContext = await buildGitContext(this.config.cwd)
const systemPrompt = [
  config.systemPrompt,
  gitContext && `\n## Repository Context\n${gitContext}`,
].filter(Boolean).join('\n')
```

This runs three parallel git commands at startup (the `Promise.all` ensures they don't serialize) and adds perhaps 5-10 lines to the system prompt. The model immediately knows where the conversation starts in the repository's history, which informs how it describes commits and what style to use for commit messages.

## Detecting Transient Git States

Some git operations leave the repository in a temporary state — during a rebase, merge, cherry-pick, or revert, the working tree contains incoming changes that the user didn't make intentionally. Offering to commit during these states would disrupt the git workflow.

Check for these states by looking for well-known files that git creates:

```typescript
import fs from 'fs/promises'

export async function isInTransientGitState(cwd?: string): Promise<boolean> {
  const gitRoot = findGitRootCached(cwd ?? process.cwd())
  if (!gitRoot) return false

  const gitDir = join(gitRoot, '.git')
  const transientMarkers = [
    'MERGE_HEAD',        // active merge
    'CHERRY_PICK_HEAD',  // active cherry-pick
    'REVERT_HEAD',       // active revert
    'REBASE_HEAD',       // active rebase (modern git)
    join('rebase-merge', 'head-name'),  // rebase in progress (older git)
    join('rebase-apply', 'head-name'),  // rebase apply in progress
  ]

  const checks = await Promise.allSettled(
    transientMarkers.map(marker =>
      fs.access(join(gitDir, marker))
    )
  )

  return checks.some(r => r.status === 'fulfilled')
}
```

When a transient state is detected, the assistant should acknowledge it:

```
I can see you're in the middle of a merge/rebase. I'll avoid creating commits 
until you complete or abort the current operation. Let me know how you'd 
like to proceed.
```

## PR Creation with gh

Creating pull requests through the GitHub CLI (`gh`) follows naturally from the git integration. The `BashTool` can invoke `gh pr create` directly, and the model's system prompt includes detailed instructions on how to do so safely (check remote state, gather commits since branch point, write a summary). What you add here is the PR attribution text:

```typescript
// PR body template the model uses
const PR_BODY_TEMPLATE = `## Summary
{DESCRIPTION}

## Test plan
{TEST_PLAN}

🤖 Generated with AI assistance`
```

The `getAttributionTexts().pr` field provides this footer. Adjust the text to match whatever attribution style your team prefers. The model slots in the summary and test plan from its analysis of the diff, and the footer appears at the end of every AI-generated PR description.

## Integrating with the Session

At startup, the `QueryEngine` now runs:

```typescript
// src/QueryEngine.ts
export class QueryEngine {
  private async buildInitialSystemPrompt(): Promise<string> {
    const base = this.config.systemPrompt
    const gitContext = await buildGitContext(this.config.cwd)

    return [base, gitContext && `\n## Repository Context\n${gitContext}`]
      .filter(Boolean)
      .join('\n')
  }
}
```

And the attribution texts are available to any code path that creates commits or PRs. Add a getter to the engine:

```typescript
getAttributionTexts(): AttributionTexts {
  return getAttributionTexts()
}
```

The model already has the commit workflow in its system prompt from the BashTool description. The attribution text is passed in that same description, so the model ends every commit message with the Co-Authored-By trailer without needing to be reminded.

Test the full workflow:

```
bun run src/cli.ts "create a simple README.md for this project and commit it"
```

The model will read the project structure with `GlobTool`, understand the codebase with `FileReadTool`, write a `README.md` with the edit tool, then issue the git commands through `BashTool`: `git add README.md`, followed by `git commit -m` with a message that ends with the attribution trailer. The commit lands in the repository's history with an honest record of who — and what — made it.
