# Chapter 14: Code Search with ripgrep and Glob

A coding assistant needs to find things. "Where is the `UserService` class defined?" "Which files import from `../auth`?" "Show me every file that ends in `.test.ts`." These questions require two different capabilities: pattern-matching file contents (grep) and pattern-matching file names (glob). Both need to be fast — a search that takes 30 seconds on a medium-sized codebase is useless in a conversational context.

The answer to both is ripgrep. It's faster than the system `grep` by an order of magnitude on most codebases, respects `.gitignore` automatically, handles binary file detection, runs across multiple threads, and ships as a single static binary that you can vendor with your package. By the end of this chapter, both `GrepTool` (content search) and `GlobTool` (filename search via `rg --files`) are wired into your registry and the assistant can navigate real codebases.

## Why ripgrep

The standard `grep` command is a single-threaded POSIX utility designed for line-by-line processing of individual files. It works on one file at a time, has no built-in gitignore awareness, and has to read every byte of every file. On a codebase with 50,000 files, searching for a symbol name with `grep -r` means opening 50,000 file handles and reading through binary assets, `node_modules`, compiled output, and `.git` internals — most of which are irrelevant.

ripgrep addresses all of this. It uses multiple threads (one per CPU core by default) and SIMD instructions to scan file contents faster than memory bandwidth. It reads `.gitignore` and `.ignore` files by default, so `node_modules`, `dist`, and build output are automatically excluded. It detects binary files and skips them. It uses memory-mapped I/O on large files. The practical result is that on a typical TypeScript monorepo, `rg` finds results in under a second where `grep -r` takes 30.

## Vendoring the Binary

ripgrep is a Rust binary, not an npm package. You can vendor pre-compiled binaries for each platform and architecture in a `vendor/ripgrep/` directory:

```
vendor/ripgrep/
  x64-linux/rg
  arm64-darwin/rg
  x64-darwin/rg
  x64-win32/rg.exe
  arm64-win32/rg.exe
```

Download the appropriate release from the [ripgrep GitHub releases page](https://github.com/BurntSushi/ripgrep/releases) and place the binary in the corresponding directory. At runtime, the binary is selected by platform and architecture:

```typescript
// src/utils/ripgrep.ts
import { platform, arch } from 'os'
import { resolve, join } from 'path'
import { fileURLToPath } from 'url'

const __dirname = join(fileURLToPath(import.meta.url), '../')

function getRipgrepBinaryPath(): string {
  // Check for system ripgrep first (opt-in via env var)
  if (process.env.USE_SYSTEM_RIPGREP === 'true') {
    return 'rg'  // relies on PATH, not full path
  }

  const plat = process.platform  // 'linux' | 'darwin' | 'win32'
  const cpu = process.arch        // 'x64' | 'arm64'
  const ext = plat === 'win32' ? '.exe' : ''

  return resolve(
    __dirname,
    'vendor', 'ripgrep',
    `${cpu}-${plat}`,
    `rg${ext}`,
  )
}
```

One security note worth keeping in mind: when using a system-installed `rg`, pass just `'rg'` as the command and let the OS resolve it, rather than using the resolved absolute path from `which`. On Windows, the current directory is searched before `PATH` entries, so using a found absolute path could execute a malicious `rg.exe` in the project root. Passing just `'rg'` uses `NoDefaultCurrentDirectoryInExePath` protection.

On macOS, first-run bundled binaries may be quarantined by Gatekeeper. The simplest approach is to instruct users to remove the quarantine attribute manually (`xattr -d com.apple.quarantine vendor/ripgrep/arm64-darwin/rg`) or to set `USE_SYSTEM_RIPGREP=true` and use a Homebrew-installed ripgrep instead.

## The ripGrep Wrapper

The core wrapper spawns ripgrep as a child process and returns its output as an array of lines:

```typescript
// src/utils/ripgrep.ts
import { execFile } from 'child_process'

const MAX_BUFFER = 20_000_000  // 20 MB — large monorepos can produce many paths

export class RipgrepTimeoutError extends Error {
  constructor(
    message: string,
    public readonly partialResults: string[],
  ) {
    super(message)
    this.name = 'RipgrepTimeoutError'
  }
}

export async function ripGrep(
  args: string[],
  targetPath: string,
  signal: AbortSignal,
): Promise<string[]> {
  const rgPath = getRipgrepBinaryPath()
  const timeout = 20_000  // 20s default; 60s on WSL where disk I/O is slower

  return new Promise((resolve, reject) => {
    const child = execFile(
      rgPath,
      [...args, targetPath],
      {
        maxBuffer: MAX_BUFFER,
        timeout,
        killSignal: 'SIGKILL',  // SIGTERM may not stop rg during heavy I/O
        signal,
      },
      (error, stdout, stderr) => {
        if (!error) {
          resolve(parseLines(stdout))
          return
        }

        // Exit code 1 = no matches — this is normal, not an error
        if (error.code === 1) {
          resolve([])
          return
        }

        const isTimeout =
          error.signal === 'SIGTERM' ||
          error.signal === 'SIGKILL' ||
          error.code === 'ABORT_ERR'

        const lines = parseLines(stdout)

        if (isTimeout && lines.length === 0) {
          reject(new RipgrepTimeoutError(
            `Search timed out after ${timeout / 1000}s. Try a more specific path or pattern.`,
            lines,
          ))
          return
        }

        // Partial results on timeout are better than nothing
        resolve(lines)
      },
    )
  })
}

function parseLines(stdout: string): string[] {
  return stdout
    .trim()
    .split('\n')
    .map(line => line.replace(/\r$/, ''))  // strip Windows CRLF
    .filter(Boolean)
}
```

ripgrep's exit codes have specific meanings: `0` means at least one match was found, `1` means no matches were found (not an error), `2` means there was a real error (bad pattern, unreadable directory). Your wrapper must treat code `1` as an empty result, not a failure. Many wrappers get this wrong and surface "no matches" as an error to the model.

One edge case worth knowing: in heavily containerized environments where thread creation is constrained, ripgrep may fail with `os error 11` (`Resource temporarily unavailable`). If you see this, re-spawning with `-j 1` (single thread) typically resolves it.

## GrepTool: Content Search

The `GrepTool` wraps ripgrep's content-search mode. Its three output modes map directly to ripgrep flags:

- `files_with_matches` → `rg -l` (list matching file paths only)
- `content` → default ripgrep output (matching lines with optional context)  
- `count` → `rg -c` (match count per file)

The Zod schema mirrors the ripgrep command-line interface closely, including the conventional `-A`, `-B`, `-C` flag names for context lines:

```typescript
// src/tools/GrepTool.ts
import { z } from 'zod'
import fs from 'fs/promises'
import { ripGrep } from '../utils/ripgrep.js'
import { expandPath, toRelativePath } from '../utils/path.js'
import type { Tool, ToolContext, ToolResult } from './Tool.js'

const inputSchema = z.object({
  pattern: z.string()
    .describe('Regular expression pattern to search for'),
  path: z.string().optional()
    .describe('File or directory to search. Defaults to cwd.'),
  glob: z.string().optional()
    .describe('Glob pattern to filter files (e.g. "*.ts", "*.{ts,tsx}")'),
  output_mode: z.enum(['content', 'files_with_matches', 'count'])
    .optional()
    .default('files_with_matches'),
  '-A': z.number().int().optional()
    .describe('Lines of context after each match'),
  '-B': z.number().int().optional()
    .describe('Lines of context before each match'),
  '-C': z.number().int().optional()
    .describe('Lines of context before and after each match'),
  '-n': z.boolean().optional().default(true)
    .describe('Show line numbers (content mode only)'),
  '-i': z.boolean().optional().default(false)
    .describe('Case-insensitive search'),
  type: z.string().optional()
    .describe('File type filter (e.g. "ts", "py", "rust")'),
  head_limit: z.number().int().optional()
    .describe('Limit results to first N entries. Default 250. Pass 0 for unlimited.'),
  multiline: z.boolean().optional().default(false)
    .describe('Allow patterns to span multiple lines'),
})
```

The `type` parameter is particularly useful — `type: 'ts'` tells ripgrep to search only TypeScript files using its built-in file type definitions, which is more efficient than passing `--glob '*.ts'` because ripgrep knows that TypeScript includes both `.ts` and `.tsx` extensions.

The VCS directories that ripgrep excludes by default (`.git`, `.svn`, `.hg`) need to be explicitly added as `--glob` exclusions when running with `--no-ignore`, since the tool overrides the default gitignore behavior:

```typescript
type GrepInput = z.infer<typeof inputSchema>

const VCS_EXCLUDE = ['.git', '.svn', '.hg', '.bzr', '.jj']

async function buildRipgrepArgs(input: GrepInput): Promise<string[]> {
  const {
    pattern, glob, type, output_mode = 'files_with_matches',
    '-A': after, '-B': before, '-C': context, '-n': lineNumbers = true,
    '-i': caseInsensitive = false, head_limit, multiline = false,
  } = input

  const args = ['--hidden']  // include dotfiles

  // Exclude VCS directories — they create noise and aren't user code
  for (const dir of VCS_EXCLUDE) {
    args.push('--glob', `!${dir}`)
  }

  // Limit line length — prevents base64/minified code from swamping output
  args.push('--max-columns', '500')

  if (multiline) args.push('-U', '--multiline-dotall')
  if (caseInsensitive) args.push('-i')

  // Output mode flags
  if (output_mode === 'files_with_matches') args.push('-l')
  else if (output_mode === 'count') args.push('-c')

  // Line numbers only make sense in content mode
  if (output_mode === 'content' && lineNumbers) args.push('-n')

  // Context lines (content mode only)
  if (output_mode === 'content') {
    if (context !== undefined) {
      args.push('-C', String(context))
    } else {
      if (before !== undefined) args.push('-B', String(before))
      if (after !== undefined) args.push('-A', String(after))
    }
  }

  // Pattern — if it starts with '-', use -e to prevent it being parsed as a flag
  if (pattern.startsWith('-')) {
    args.push('-e', pattern)
  } else {
    args.push(pattern)
  }

  if (type) args.push('--type', type)

  if (glob) {
    // Split on spaces, but keep brace-expanded patterns together: "*.{ts,tsx}" stays whole
    const patterns = glob.split(/\s+/)
    for (const p of patterns) {
      args.push('--glob', p)
    }
  }

  return args
}
```

The `--max-columns 500` flag is important: without it, a single minified JavaScript file or base64-encoded binary blob in a match can produce lines hundreds of thousands of characters long, which saturates the tool result budget with useless content.

## Pagination with head_limit and offset

A search for a common word in a large codebase can return thousands of results. Giving all of them to the model fills the context window without providing useful signal. The `head_limit` and `offset` parameters implement server-side pagination:

```typescript
const DEFAULT_HEAD_LIMIT = 250

function applyHeadLimit<T>(
  items: T[],
  limit: number | undefined,
  offset: number = 0,
): { items: T[]; truncated: boolean } {
  // Explicit 0 = unlimited (escape hatch for when the model really needs everything)
  if (limit === 0) {
    return { items: items.slice(offset), truncated: false }
  }

  const effective = limit ?? DEFAULT_HEAD_LIMIT
  const sliced = items.slice(offset, offset + effective)
  const truncated = items.length - offset > effective

  return { items: sliced, truncated }
}
```

When the model receives a result with `truncated: true`, it knows there are more matches and can issue a follow-up search with `offset: 250` to get the next page. This is better than returning everything: the model can decide whether it has enough information from the first 250 results or needs to paginate.

## Result Sorting by Modification Time

For `files_with_matches` mode, the results are sorted by modification time, most recently modified first. This is a subtle UX choice that pays dividends: when a developer asks "where is the function that handles login?", the most recently edited files are the most likely to be what they're actively working on. Sorting by mtime puts the relevant files near the top of the result list.

```typescript
// Sort results by mtime descending
const stats = await Promise.allSettled(
  results.map(p => fs.stat(p))
)
const sorted = results
  .map((path, i) => {
    const s = stats[i]
    return [path, s?.status === 'fulfilled' ? s.value.mtimeMs : 0] as const
  })
  .sort((a, b) => b[1] - a[1])  // newest first
  .map(([path]) => path)
```

`Promise.allSettled` instead of `Promise.all` ensures a single `ENOENT` (file deleted between ripgrep's scan and the stat) doesn't reject the whole batch. Files that can't be stated sort with `mtime = 0` and end up at the bottom of the list.

## Assembling GrepTool

With the helpers in place, the full `GrepTool` export ties everything together:

```typescript
// src/tools/GrepTool.ts (continued)

export const GrepTool: Tool<typeof inputSchema> = {
  name: 'Grep',
  description: [
    'Search file contents using regular expressions.',
    'output_mode controls what is returned:',
    '  files_with_matches — list of matching file paths (default)',
    '  content — matching lines with optional context (-A/-B/-C)',
    '  count — match count per file',
    'Use type: "ts" to limit to TypeScript files, type: "py" for Python, etc.',
  ].join('\n'),
  inputSchema,
  isConcurrencySafe: true,
  checkPermissions: () => true,

  async call(input, context): Promise<ToolResult> {
    const { path: inputPath, output_mode = 'files_with_matches', head_limit } = input
    const targetPath = inputPath
      ? expandPath(inputPath)
      : context.cwd

    const args = await buildRipgrepArgs(input)

    let results: string[]
    try {
      results = await ripGrep(args, targetPath, context.signal)
    } catch (e: any) {
      return { content: `Search failed: ${e.message}`, isError: true }
    }

    // For files_with_matches, sort by mtime so newest files appear first
    if (output_mode === 'files_with_matches') {
      const stats = await Promise.allSettled(results.map(p => fs.stat(p)))
      results = results
        .map((p, i) => {
          const s = stats[i]
          return [p, s.status === 'fulfilled' ? s.value.mtimeMs : 0] as const
        })
        .sort((a, b) => b[1] - a[1])
        .map(([p]) => p)
    }

    const { items, truncated } = applyHeadLimit(results, head_limit)
    const relativeItems = items.map(p => toRelativePath(p, context.cwd))

    const suffix = truncated
      ? `\n(${results.length - items.length} more results omitted — use head_limit: 0 for all)`
      : ''

    return { content: relativeItems.join('\n') + suffix }
  },
}
```

## GlobTool: Filename Search

`GlobTool` uses the same ripgrep binary but in `--files` mode, which lists matching files rather than searching their contents. The Zod schema is simpler — just a pattern and an optional search directory:

```typescript
// src/tools/GlobTool.ts
import { z } from 'zod'
import fs from 'fs/promises'
import { ripGrep } from '../utils/ripgrep.js'
import { expandPath, toRelativePath } from '../utils/path.js'
import type { Tool, ToolContext, ToolResult } from './Tool.js'

function isENOENT(e: unknown): boolean {
  return (e as NodeJS.ErrnoException).code === 'ENOENT'
}

const inputSchema = z.object({
  pattern: z.string()
    .describe('Glob pattern to match files against (e.g. "**/*.ts", "src/**/*.test.ts")'),
  path: z.string().optional()
    .describe('Directory to search in. Defaults to cwd.'),
})
```

The implementation converts the glob pattern to ripgrep arguments:

```typescript
export const GlobTool: Tool<typeof inputSchema> = {
  name: 'Glob',
  description: 'Find files matching a glob pattern. Returns matching file paths sorted by modification time.',
  inputSchema,
  isConcurrencySafe: true,
  checkPermissions: () => true,

  async call(input, context): Promise<ToolResult> {
    const { pattern, path } = input
    const searchDir = path ? expandPath(path) : context.cwd

    // Validate directory exists
    try {
      const stats = await fs.stat(searchDir)
      if (!stats.isDirectory()) {
        return { content: `Not a directory: ${searchDir}`, isError: true }
      }
    } catch (e) {
      if (isENOENT(e)) return { content: `Directory not found: ${searchDir}`, isError: true }
      throw e
    }

    const args = [
      '--files',
      '--glob', pattern,
      '--sort=modified',  // most recently modified first
      '--no-ignore',      // don't skip untracked files
      '--hidden',         // include dotfiles
    ]

    const results = await ripGrep(args, searchDir, context.signal)

    const LIMIT = 100
    const truncated = results.length > LIMIT
    const files = results
      .slice(0, LIMIT)
      .map(p => toRelativePath(p, context.cwd))  // relative paths save tokens

    const suffix = truncated
      ? `\n(${results.length - LIMIT} more files omitted — use a more specific pattern)`
      : ''

    return { content: files.join('\n') + suffix }
  },
}
```

The result limit of 100 files is conservative. A glob like `**/*.ts` on a large repo could match 50,000 files — returning them all would consume enormous context. When results are truncated, the model should be told to use a more specific pattern (`src/components/**/*.ts` instead of `**/*.ts`) rather than paginating through all matches.

## Relative Paths in Results

Both tools convert absolute paths to relative paths before returning them. This is a token optimization: `/Users/alice/Projects/myapp/src/components/Button.tsx` is 55 characters; `src/components/Button.tsx` is 24 characters. Over hundreds of search results, this saves thousands of tokens per search.

```typescript
// src/utils/path.ts
import { relative, sep } from 'path'

export function toRelativePath(absolutePath: string, cwd: string): string {
  const rel = relative(cwd, absolutePath)
  // If the relative path escapes cwd (starts with '..'), keep absolute
  if (rel.startsWith('..')) return absolutePath
  // Normalize to forward slashes on Windows
  return rel.split(sep).join('/')
}
```

The `..` escape check matters: if the user is in `/projects/app` and ripgrep finds a file in `/projects/shared`, the relative path would be `../shared/something.ts`. Keeping that as an absolute path makes it unambiguous where the file lives.

## Registering Both Tools

Update `src/tools/index.ts` to include both new tools:

```typescript
// src/tools/index.ts
import { FileReadTool } from './FileReadTool.js'
import { FileEditTool } from './FileEditTool.js'
import { BashTool } from './BashTool.js'
import { GrepTool } from './GrepTool.js'
import { GlobTool } from './GlobTool.js'
import type { Tool } from './Tool.js'
import type { ZodTypeAny } from 'zod'

export function getAllTools(): Tool<ZodTypeAny>[] {
  return [
    FileReadTool,
    FileEditTool,
    BashTool,
    GrepTool,
    GlobTool,
  ]
}
```

## The Difference in Practice

The two tools handle different questions. `GlobTool` answers "what files exist that match this naming pattern?" — it's structural exploration. `GrepTool` answers "where does this symbol, string, or pattern appear?" — it's content discovery.

A typical multi-step investigation might look like: the model uses `GlobTool` with `**/*.ts` in `src/auth/` to discover the files in that directory, then uses `GrepTool` with pattern `class.*Service` to find service classes across the codebase, then uses `FileReadTool` with offset/limit to read the relevant sections of the files it found. The three tools complement each other — glob narrows the search space by name, grep narrows it by content, and read retrieves the actual code.

Test both tools:

```
bun run src/cli.ts "find all TypeScript files in src/ that import from react"
```

The model should issue a `Grep` call with `pattern: "from 'react'"` and `type: "ts"`. The result comes back in under a second for most codebases, sorted with the most recently edited files first. The assistant can immediately follow up by reading the specific lines around each import match, since ripgrep's `-C` context flag shows the surrounding lines when `output_mode: "content"` is used.
