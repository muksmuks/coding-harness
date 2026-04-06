# Chapter 13: Shell Execution

Of all the tools a coding assistant can have, the one that makes it genuinely powerful is also the one that requires the most care: the ability to run arbitrary shell commands. Read a file, and you've seen the code. Run `npm test`, and you know whether the code works. Run `git diff HEAD`, and you understand what changed. Shell execution turns the assistant from a code suggester into an active participant in the development workflow.

The implementation challenge is not spawning a process — that's a few lines of Node. The challenge is doing it safely, with bounded output, a configurable timeout, and enough security analysis to catch commands that would bypass permission rules entirely. By the end of this chapter, your assistant has a `BashTool` that runs shell commands, streams output, kills timed-out processes cleanly, and rejects a set of patterns that the security layer can't safely permit.

## Choosing the Shell

The tool doesn't run commands in a bare process — it executes them through the user's shell, which means `$PATH`, shell functions, and shell aliases all work as expected. On macOS and Linux, that shell is either `bash` or `zsh`. On Windows, it's PowerShell.

Detect the user's preferred shell from `$SHELL`, then fall back to common installation paths:

```typescript
// src/utils/shell.ts
import { execFileSync } from 'child_process'
import { accessSync, constants } from 'fs'

export function findShell(): string {
  const preferred = process.env.SHELL
  if (preferred && isExecutable(preferred)) {
    return preferred
  }

  const candidates = [
    '/bin/zsh', '/usr/bin/zsh', '/usr/local/bin/zsh',
    '/bin/bash', '/usr/bin/bash', '/usr/local/bin/bash',
  ]
  for (const shell of candidates) {
    if (isExecutable(shell)) return shell
  }

  return '/bin/sh'  // POSIX fallback
}

function isExecutable(path: string): boolean {
  try {
    accessSync(path, constants.X_OK)
    return true
  } catch {
    return false
  }
}
```

The `accessSync` call checks the executable bit. The fallback to `/bin/sh` matters on containers and minimal environments where bash or zsh may not be installed.

## Spawning with Output Capture

Node's `child_process.spawn` is the right primitive here, not `exec`. The difference is buffering: `exec` collects all output in memory and delivers it when the process exits. `spawn` delivers output as it arrives. For a shell command that runs a test suite or builds a project, you want the output flowing as it appears, not in one giant dump after the build finishes.

```typescript
// src/utils/exec.ts
import { spawn } from 'child_process'

export interface ExecResult {
  stdout: string
  stderr: string
  exitCode: number
  signal: string | null
}

export interface ExecOptions {
  timeout?: number
  signal?: AbortSignal
  cwd?: string
  env?: NodeJS.ProcessEnv
}

const DEFAULT_TIMEOUT_MS = 30 * 60 * 1000  // 30 minutes
const MAX_OUTPUT_CHARS = 100_000  // ~25K tokens at 4 chars/token
```

The output limit matters. A command like `find / -name "*.ts"` or `cat large-generated-file.ts` can produce megabytes of output. Feeding 500,000 tokens of output into the model's context window is wasteful and expensive. The limit keeps results useful while preventing runaway commands from dominating context.

```typescript
export function exec(
  command: string,
  shell: string,
  options: ExecOptions = {},
): Promise<ExecResult> {
  return new Promise((resolve, reject) => {
    const { timeout = DEFAULT_TIMEOUT_MS, signal, cwd, env } = options

    // Don't spawn if already aborted
    if (signal?.aborted) {
      resolve({ stdout: '', stderr: '', exitCode: -1, signal: 'ABORT' })
      return
    }

    const child = spawn(shell, ['-c', command], {
      cwd: cwd ?? process.cwd(),
      env: { ...process.env, ...env },
      stdio: ['ignore', 'pipe', 'pipe'],
    })

    let stdout = ''
    let stderr = ''
    let outputTruncated = false

    child.stdout.on('data', (chunk: Buffer) => {
      const text = chunk.toString('utf8')
      const remaining = MAX_OUTPUT_CHARS - stdout.length
      if (remaining <= 0) {
        outputTruncated = true
        return
      }
      stdout += text.slice(0, remaining)
      if (text.length > remaining) outputTruncated = true
    })

    child.stderr.on('data', (chunk: Buffer) => {
      stderr += chunk.toString('utf8')
    })

    // Timeout — kill the process group, not just the child
    const timer = setTimeout(() => {
      try {
        process.kill(-child.pid!, 'SIGTERM')
      } catch {
        child.kill('SIGTERM')
      }
      setTimeout(() => {
        try { process.kill(-child.pid!, 'SIGKILL') } catch { child.kill('SIGKILL') }
      }, 5000)
    }, timeout)

    // Abort signal — cancel the process immediately
    const onAbort = () => {
      clearTimeout(timer)
      try {
        process.kill(-child.pid!, 'SIGTERM')
      } catch {
        child.kill('SIGTERM')
      }
      resolve({ stdout, stderr, exitCode: -1, signal: 'ABORT' })
    }
    signal?.addEventListener('abort', onAbort, { once: true })

    child.on('close', (code, sig) => {
      clearTimeout(timer)
      signal?.removeEventListener('abort', onAbort)

      if (outputTruncated) {
        stdout += `\n\n... [Output truncated at ${MAX_OUTPUT_CHARS} characters] ...`
      }

      resolve({
        stdout: stripEmptyLines(stdout),  // helper defined below
        stderr: stderr.slice(0, 10_000),  // cap stderr too
        exitCode: code ?? 0,
        signal: sig,
      })
    })

    child.on('error', reject)
  })
}

function stripEmptyLines(s: string): string {
  return s.replace(/\n{3,}/g, '\n\n').trim()
}
```

The `process.kill(-child.pid!, 'SIGTERM')` call uses a negative PID to send the signal to the entire process group, not just the spawned shell. When the shell forks child processes — say, `npm install` spawns package scripts — killing only the shell leaves those children running as orphans. Killing the negative PID kills them all. The five-second `SIGKILL` fallback handles processes that ignore `SIGTERM`.

## Updating ToolContext for Shell Execution

`BashTool` needs two things the current `ToolContext` from Chapter 12 doesn't have: an `AbortSignal` for cancellation, and a mutable working-directory that persists between commands. Update `src/tools/Tool.ts`:

```typescript
// src/tools/Tool.ts — updated ToolContext
export interface ToolContext {
  readFileState: Map<string, ReadFileRecord>
  signal:        AbortSignal
  cwd:           string
  setCwd:        (cwd: string) => void
}
```

Initialise both fields alongside `readFileState` in `QueryEngine`:

```typescript
// src/QueryEngine.ts
private context: ToolContext = {
  readFileState: new Map(),
  signal:        this.abortController.signal,
  cwd:           process.cwd(),
  setCwd:        (cwd) => { this.context = { ...this.context, cwd } },
}
```

---

## The BashTool Definition

The Zod schema defines three parameters:

```typescript
// src/tools/BashTool.ts
import { z } from 'zod'
import { exec, type ExecResult } from '../utils/exec.js'
import { findShell } from '../utils/shell.js'
import type { Tool } from './Tool.js'

const inputSchema = z.object({
  command: z.string()
    .describe('The bash command to execute'),
  timeout: z.number().int().min(1).optional()
    .describe('Optional timeout in milliseconds (max 600000)'),
  description: z.string().optional()
    .describe('Brief description of what this command does'),
})

const MAX_TIMEOUT_MS = 600_000  // 10 minutes, user-configurable
const DEFAULT_TIMEOUT_MS = 120_000  // 2 minutes default
```

The `description` field is worth explaining to the model: it's what gets displayed to the user as the command runs. Without it, users see the raw command string, which for a piped `find | grep | awk` chain is cryptic. With a description like "Find TypeScript files with missing return types", the user understands the intent even before the output appears.

```typescript
export const BashTool: Tool<typeof inputSchema> = {
  name: 'Bash',
  description: 'Execute a bash command and return its output',
  inputSchema,

  isConcurrencySafe: () => false,
  checkPermissions:  async () => 'ask',

  async call(input, context) {
    const { command, timeout, description: _ } = input
    const shell = findShell()

    // Security check before execution (on the original command only)
    const securityResult = validateCommand(command)
    if (!securityResult.allowed) {
      return { content: securityResult.reason ?? 'Command not permitted.', isError: true }
    }

    const effectiveTimeout = Math.min(
      timeout ?? DEFAULT_TIMEOUT_MS,
      MAX_TIMEOUT_MS,
    )

    const result = await exec(command, shell, {
      timeout: effectiveTimeout,
      signal:  context.signal,
      cwd:     context.cwd,
    })

    if (result.signal === 'ABORT') {
      return { content: 'Command was cancelled.', isError: true }
    }

    return { content: buildOutput(result) }
  },
}

function buildOutput(result: ExecResult): string {
  const parts: string[] = []

  if (result.stdout) parts.push(result.stdout)
  if (result.stderr) parts.push(`--- stderr ---\n${result.stderr}`)

  if (result.exitCode !== 0 && result.exitCode !== null) {
    parts.push(`Exit code: ${result.exitCode}`)
  }

  return parts.join('\n').trim() || '(no output)'
}
```

## Security: What the Shell Can Hide

The fundamental tension with shell execution is that the command string can embed operations that look like benign arguments but are actually code execution. The classic example is command substitution: `echo $(cat ~/.ssh/id_rsa)` looks like an `echo` call but actually reads your SSH private key and sends it to the model's context. Your permission system might allow `echo`, but it cannot safely allow everything that can be embedded inside an `echo` argument.

Add a `validateCommand` function to `BashTool.ts` that checks the command against patterns before execution. The patterns fall into several categories, each blocking a different class of bypass.

Command substitution in its three forms — `$(...)`, `` `...` ``, and process substitution `<(...)` — can execute arbitrary code as a side effect of evaluating an argument. Block all three:

```typescript
const COMMAND_SUBSTITUTION_PATTERNS: Array<{ pattern: RegExp; message: string }> = [
  { pattern: /\$\(/, message: '$() command substitution' },
  { pattern: /`[^`]*`/, message: 'backtick command substitution' },
  { pattern: /<\(/, message: 'process substitution <()' },
  { pattern: />\(/, message: 'process substitution >()' },
  { pattern: /\$\{/, message: '${} parameter expansion' },
]
```

Parameter expansion (`${VAR}`) is blocked because it can include indirect expansion (`${!VAR}`) and array expansion (`${arr[@]}`), which can expose environment variables or execute code depending on the shell.

Obfuscated flags are another bypass vector. The model might be allowed to run `rm` but not `rm -rf /`. If the permission check strips leading dashes to find the base command, a flag like `rm --no-preserve-root -rf` could slip through. More subtle: some shells allow flags to be passed positionally through environment variables, and `IFS` injection can split a seemingly safe string into multiple commands. Block `IFS` assignment in the command:

```typescript
const DANGEROUS_ENV_PATTERNS = [
  /(?:^|[\s;|&])IFS\s*=/,  // IFS injection
  /(?:^|[\s;|&])PATH\s*=/,  // PATH hijacking
]
```

Newlines inside command strings are blocked entirely — they're the most direct way to inject a second command into what appears to be a single command:

```typescript
function removeHeredocContent(command: string): string {
  // Strip <<EOF...EOF blocks so their internal newlines don't trip the check
  return command.replace(/<<-?\s*(\w+)[\s\S]*?\1/g, '')
}

function validateNoNewlines(command: string): boolean {
  // Allow newlines only inside heredocs (<<EOF...EOF)
  const withoutHeredocs = removeHeredocContent(command)
  return !withoutHeredocs.includes('\n')
}
```

Zsh adds its own attack surface. Block Zsh-specific dangerous commands — `zmodload` (loads arbitrary modules that can do file I/O, network I/O, and process execution without touching the filesystem in an obvious way), `emulate` (an eval equivalent), `zpty` (executes commands through a pseudo-terminal), and `ztcp` (raw TCP connections for data exfiltration). Block them by name when Zsh is detected as the shell:

```typescript
const ZSH_DANGEROUS_COMMANDS = new Set([
  'zmodload', 'emulate', 'sysopen', 'sysread', 'syswrite',
  'zpty', 'ztcp', 'zsocket', 'mapfile',
  'zf_rm', 'zf_mv', 'zf_ln', 'zf_chmod',
])
```

Your `validateCommand` function applies these checks in sequence:

```typescript
interface ValidationResult {
  allowed: boolean
  reason?: string
}

function validateCommand(command: string): ValidationResult {
  // Check command substitution patterns
  for (const { pattern, message } of COMMAND_SUBSTITUTION_PATTERNS) {
    if (pattern.test(command)) {
      return { allowed: false, reason: `Command contains ${message}, which is not permitted.` }
    }
  }

  // Check dangerous env var patterns
  for (const pattern of DANGEROUS_ENV_PATTERNS) {
    if (pattern.test(command)) {
      return { allowed: false, reason: 'Command contains dangerous environment variable manipulation.' }
    }
  }

  // Check for newlines (outside heredocs)
  if (!validateNoNewlines(command)) {
    return { allowed: false, reason: 'Command contains embedded newlines, which are not permitted.' }
  }

  // Check Zsh-specific dangerous commands
  const baseCommands = extractBaseCommands(command)
  for (const cmd of baseCommands) {
    if (ZSH_DANGEROUS_COMMANDS.has(cmd)) {
      return { allowed: false, reason: `Command '${cmd}' is not permitted.` }
    }
  }

  return { allowed: true }
}
```

`extractBaseCommands` parses the command string to find the first word of each pipe/semicolon-separated segment. A simple implementation splits on `|`, `&&`, `||`, and `;` and extracts the first non-flag token from each segment. A full implementation would use a shell AST parser like `tree-sitter` with the `tree-sitter-bash` grammar for accurate parsing, but the regex approach catches the common cases:

```typescript
function extractBaseCommands(command: string): string[] {
  return command
    .split(/\||&&|\|\||;/)
    .map(segment => segment.trim().split(/\s+/).find(t => t && !t.startsWith('-')) ?? '')
    .filter(Boolean)
}
```

## Output Truncation and the Accumulator

The output truncation logic above cuts off at a character limit and discards everything after. A better approach is an `EndTruncatingAccumulator` that preserves both the head and tail of the output — for long-running commands like test suites, the end of the output (the test summary, the final error) is usually more valuable than the beginning (test cases passing). Add it to `src/utils/exec.ts` and use it in place of the plain string accumulator:

```typescript
class EndTruncatingAccumulator {
  private head = ''
  private tail = ''
  private truncated = false
  private readonly headLimit: number
  private readonly tailLimit: number

  constructor(totalLimit: number) {
    this.headLimit = Math.floor(totalLimit * 0.3)
    this.tailLimit = Math.floor(totalLimit * 0.7)
  }

  append(text: string): void {
    if (!this.truncated && this.head.length < this.headLimit) {
      const remaining = this.headLimit - this.head.length
      this.head += text.slice(0, remaining)
      if (text.length > remaining) {
        this.truncated = true
        // Start filling the tail buffer with the overflow
        this.tail = text.slice(remaining)
      }
    } else if (this.truncated) {
      this.tail += text
      // Keep only the last tailLimit characters of the tail
      if (this.tail.length > this.tailLimit) {
        this.tail = this.tail.slice(this.tail.length - this.tailLimit)
      }
    }
  }

  toString(): string {
    if (!this.truncated) return this.head
    const skipped = '...[output truncated]...'
    return `${this.head}\n${skipped}\n${this.tail}`
  }
}
```

The 30/70 split is deliberate: most of the context budget goes to the tail, because the last lines of a command's output — the error message, the test count, the build result — are almost always what matters.

## Working Directory Persistence

One subtle requirement: the shell's working directory needs to persist between commands in a session. When the model runs `cd src && npm test`, it expects that a subsequent command runs from `src/`. But each `exec` call spawns a new shell process, so `cd` changes are lost between calls.

Track the working directory by appending a `pwd` marker to every command and capturing its output. This runs inside `BashTool.call()` after the security check but before passing the command to `exec`:

```typescript
// src/tools/BashTool.ts — inside call(), after validateCommand passes

// Append pwd capture to the validated command
// Note: security check ran on `command` before this epilog is added
const CWD_MARKER = '___CWD___'
const commandWithCwd = `${command}; echo "${CWD_MARKER}$(pwd)"`

const result = await exec(commandWithCwd, shell, {
  timeout: effectiveTimeout,
  signal:  context.signal,
  cwd:     context.cwd,
})

// Extract and store the captured working directory
const cwdIndex = result.stdout.lastIndexOf(CWD_MARKER)
if (cwdIndex !== -1) {
  const capturedCwd = result.stdout.slice(cwdIndex + CWD_MARKER.length).trim()
  result.stdout = result.stdout.slice(0, cwdIndex).trimEnd()
  context.setCwd(capturedCwd)
}
```

The shell evaluates the entire string in one process, so a `cd` in the user's command is reflected in the appended `pwd`. The next `exec` call passes `context.cwd` as the `cwd` option to `spawn`, so the new shell starts in the right directory.

## Registering the Tool

Add `BashTool` to your tool registry:

```typescript
// src/tools/index.ts — updated getAllTools()
import { EchoTool }     from './EchoTool.js'
import { FileReadTool } from './FileReadTool.js'
import { FileEditTool } from './FileEditTool.js'
import { BashTool }     from './BashTool.js'

export function getAllTools() {
  return [
    EchoTool,
    FileReadTool,
    FileEditTool,
    BashTool,
  ]
}
```

Now test it:

```
bun run src/cli.ts "run the tests and tell me if they pass"
```

The model will issue a `Bash` tool call with something like `npm test` or `bun test`. The `BashTool` spawns the shell, runs the test command, streams output to the accumulator, and returns the result. The model reads the test output and reports whether tests passed, failed, and which specific tests failed.

The security validation runs before every execution. A user who asks "what's in my SSH keys?" will get the model generating a `cat ~/.ssh/id_rsa` command — which passes `validateCommand` — but the permission system will catch it at the permission layer with a "read denied: ~/.ssh" rule. The security patterns in `validateCommand` catch the cases where the command is designed to look like something else while doing something dangerous.

The combination — output limits, timeout, process group killing, and command pattern validation — makes shell execution safe enough to be on by default while still being genuinely useful. Commands run in reasonable time, don't consume the whole context window with output, and can't quietly exfiltrate data through substitution tricks.
