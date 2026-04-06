# Chapter 12: File System Tools

The model can reason about code, but it can only act on code through tools. The two tools that do almost all the work in a coding assistant are also the simplest conceptually: read a file, edit a file. Everything else — search, shell execution, git — builds on the assumption that these two primitives work correctly and safely.

Getting them right takes more care than the simplicity of the concept implies. Reading a large file without limits will exhaust the context window. Editing a file without reading it first risks overwriting changes made since the last read. Accepting a relative path and joining it naively opens a path-traversal vulnerability. By the end of this chapter you have a `FileReadTool` and `FileEditTool` that handle all of these cases, integrated into the tool registry from Chapter 9.

## Path Safety First

Both tools receive a `file_path` from the model. The model generates this path from context — the user's message, previous file reads, directory listings. Before touching the filesystem, that path needs to be normalized to an absolute path so every subsequent operation works on a canonical form.

Bun and Node provide `path.resolve()` for this, but a coding assistant also needs to handle tilde expansion (`~/Documents/file.ts` → `/Users/alice/Documents/file.ts`). Create a helper:

```typescript
// src/utils/path.ts
import { homedir } from 'os'
import { resolve } from 'path'

export function expandPath(filePath: string): string {
  if (filePath.startsWith('~')) {
    return resolve(homedir(), filePath.slice(2))
  }
  return resolve(filePath)
}
```

`resolve()` with a single argument resolves relative to `process.cwd()`, normalizes `..` and `.` components, and returns an absolute path. The tilde branch strips the `~/` prefix and resolves the rest relative to the home directory.

There's a second safety concern with Windows: UNC paths (`\\server\share\file.ts` or `//server/share/file.ts`). On Windows, calling `fs.existsSync()` or `fs.stat()` on a UNC path triggers SMB authentication, which could leak NTLM credentials to a malicious server if the model ever generates a UNC path from attacker-controlled content. The fix is to detect UNC paths and skip all filesystem checks for them — let the permission layer handle them instead:

```typescript
export function isUNCPath(filePath: string): boolean {
  return filePath.startsWith('\\\\') || filePath.startsWith('//')
}
```

## Updating the Tool Interface

Chapter 9's `Tool` interface defined `call(input)` with a single parameter. File tools need shared session state — specifically, a record of which files have been read and when. Add a `ToolContext` type to `src/tools/Tool.ts` and thread it through `call()`:

```typescript
// src/tools/Tool.ts — updated

import { z } from "zod"

type AnyZodObject = z.ZodTypeAny

export interface ReadFileRecord {
  content:   string
  timestamp: number
}

export interface ToolContext {
  readFileState: Map<string, ReadFileRecord>
}

export interface ToolResult {
  content:  string
  isError?: boolean
}

export interface Tool<TInput extends AnyZodObject = AnyZodObject> {
  name:              string
  inputSchema:       TInput
  description:       string
  call(input: z.infer<TInput>, context: ToolContext): Promise<ToolResult>
  isConcurrencySafe(input: z.infer<TInput>): boolean
  checkPermissions(input: z.infer<TInput>): Promise<"allow" | "deny" | "ask">
}
```

The `ToolContext` is created once per session in `QueryEngine` and passed to every tool call. Update `executeToolCall` in `src/tools/executor.ts` to accept and forward it:

```typescript
// src/tools/executor.ts — updated signatures

export async function executeToolCall(
  request: ToolCallRequest,
  tools:   Tool[],
  context: ToolContext,
): Promise<ToolCallResponse> {
  // ...
  const result = await tool.call(parsed.data, context)
  // ...
}
```

And create the context in `QueryEngine` alongside the tools:

```typescript
// src/QueryEngine.ts

import type { ToolContext } from "./tools/Tool.js"

export class QueryEngine {
  private tools   = getAllTools()
  private context: ToolContext = { readFileState: new Map() }
  // ...
}
```

Pass `this.context` wherever `executeToolCall` is called.

---

## FileReadTool

The read tool's Zod schema takes three parameters: the required `file_path` and two optional windowing parameters, `offset` and `limit`, that let the model read a slice of a large file instead of the whole thing:

```typescript
// src/tools/FileReadTool.ts
import { z } from 'zod'
import { readFile, stat } from 'fs/promises'
import { expandPath, isUNCPath } from '../utils/path.js'
import type { Tool, ToolContext, ToolResult } from './Tool.js'

const inputSchema = z.object({
  file_path: z.string().describe('Absolute path to the file to read'),
  offset: z.number().int().min(1).optional()
    .describe('Line number to start reading from (1-indexed)'),
  limit: z.number().int().min(1).optional()
    .describe('Maximum number of lines to read'),
})

function isENOENT(e: unknown): boolean {
  return e instanceof Error && 'code' in e && (e as NodeJS.ErrnoException).code === 'ENOENT'
}

function formatFileSize(bytes: number): string {
  if (bytes < 1024)        return `${bytes} B`
  if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`
  return `${(bytes / (1024 * 1024)).toFixed(1)} MB`
}
```

The output is the file's text content with line numbers prepended to each line. Line numbers are what make the edit tool's string-replacement approach precise: when the model sees `42: const result = compute()`, it can refer to that exact line as context in its `old_string`. Without line numbers, the model has no spatial anchor in large files.

```typescript
function addLineNumbers(content: string, startLine: number = 1): string {
  return content
    .split('\n')
    .map((line, i) => `${String(startLine + i).padStart(4)}\t${line}`)
    .join('\n')
}
```

The read implementation:

```typescript
export const FileReadTool: Tool<typeof inputSchema> = {
  name: 'Read',
  description: 'Read the contents of a file',
  inputSchema,

  isConcurrencySafe: () => true,
  checkPermissions:  async () => 'allow',

  async call(input, context) {
    const { file_path, offset, limit } = input
    const absolutePath = expandPath(file_path)

    // Skip filesystem ops for UNC paths — let permission layer decide
    if (!isUNCPath(absolutePath)) {
      let fileSize: number
      try {
        const stats = await stat(absolutePath)
        fileSize = stats.size
      } catch (e) {
        if (isENOENT(e)) {
          return { content: `File not found: ${absolutePath}`, isError: true }
        }
        throw e
      }

      // Guard against reading multi-MB files into context wholesale
      const MAX_SIZE_BYTES = 256 * 1024  // 256 KB
      if (fileSize > MAX_SIZE_BYTES && offset === undefined && limit === undefined) {
        return {
          content:
            `File is too large (${formatFileSize(fileSize)}). ` +
            `Use offset and limit to read specific sections.`,
          isError: true,
        }
      }
    }

    const raw = await readFile(absolutePath, 'utf8')
    const lines = raw.split('\n')

    const startLine = offset ?? 1
    const endLine = limit ? startLine + limit - 1 : lines.length

    const slice = lines.slice(startLine - 1, endLine)
    const content = addLineNumbers(slice.join('\n'), startLine)

    // Record that this file was read — required before edits
    context.readFileState.set(absolutePath, {
      content: raw,
      timestamp: Date.now(),
    })

    return { content }
  },
}
```

The `readFileState` map in the tool use context tracks which files the model has read and when. The edit tool checks this map before allowing any write. "Read before you write" is not just a safety pattern — it prevents a whole class of bugs where the model edits stale content, overwriting changes the user made directly in their editor between turns.

## Token Limits

The 256 KB size check above prevents the worst case, but a file well under 256 KB can still contain more than 25,000 tokens once tokenized. For your implementation a rough estimate works: one token is approximately four characters for typical ASCII source code. 25,000 tokens × 4 characters = 100,000 characters = about 100 KB.

Rather than blocking the read outright, guide the model toward windowed reads:

```typescript
const ROUGH_CHARS_PER_TOKEN = 4
const MAX_OUTPUT_TOKENS = 25_000
const MAX_CONTENT_CHARS = MAX_OUTPUT_TOKENS * ROUGH_CHARS_PER_TOKEN

if (content.length > MAX_CONTENT_CHARS && offset === undefined && limit === undefined) {
  const lineCount = lines.length
  const chunkSize = Math.floor(lineCount * (MAX_CONTENT_CHARS / raw.length))
  return {
    content:
      `File content exceeds the output token limit. ` +
      `The file has ${lineCount} lines. ` +
      `Use offset and limit to read in chunks (suggested: limit=${chunkSize}).`,
    isError: true,
  }
}
```

Telling the model the total line count and a suggested chunk size lets it plan a sequence of windowed reads without needing any additional tool calls to discover the file's dimensions.

## Blocked Device Paths

There's a subtle danger in accepting arbitrary file paths: device files. On Linux and macOS, reading `/dev/random` produces an infinite stream of bytes that will hang the process. Reading `/dev/stdin` blocks waiting for input that never comes in a non-interactive tool execution. These are not theoretical edge cases — the model, if asked to read "all files in /dev", will try them.

Block them by name:

```typescript
const BLOCKED_DEVICES = new Set([
  '/dev/zero', '/dev/random', '/dev/urandom', '/dev/full',
  '/dev/stdin', '/dev/tty', '/dev/console',
  '/dev/stdout', '/dev/stderr',
  '/dev/fd/0', '/dev/fd/1', '/dev/fd/2',
])

function isBlockedPath(filePath: string): boolean {
  if (BLOCKED_DEVICES.has(filePath)) return true
  // /proc/self/fd/0-2 are Linux aliases for stdin/stdout/stderr
  if (filePath.startsWith('/proc/') &&
    (filePath.endsWith('/fd/0') || filePath.endsWith('/fd/1') || filePath.endsWith('/fd/2'))) {
    return true
  }
  return false
}
```

Check this before any filesystem operation, after path normalization:

```typescript
if (isBlockedPath(absolutePath)) {
  return { content: `Cannot read device file: ${absolutePath}`, isError: true }
}
```

## FileEditTool

The edit tool uses a string-replacement model: the model provides `old_string` (the exact text to replace) and `new_string` (what to replace it with). This is more precise than line-number editing — you can replace a single expression inside a line without specifying where on the line it lives — and more robust than diff/patch formats that require careful line counting.

```typescript
const editInputSchema = z.object({
  file_path: z.string().describe('Absolute path to the file to edit'),
  old_string: z.string().describe('Exact text to replace. Empty string creates a new file.'),
  new_string: z.string().describe('Text to replace old_string with'),
  replace_all: z.boolean().optional().default(false)
    .describe('Replace all occurrences instead of just the first'),
})

type FileEditInput = z.infer<typeof editInputSchema>
```

The empty `old_string` convention is worth highlighting. When `old_string` is empty and the file does not exist, the tool creates the file with `new_string` as its contents. When `old_string` is empty and the file exists but is also empty, it populates it. This makes file creation and edit operations the same tool call with the same interface — the model doesn't need separate "create file" and "edit file" tools.

## Read-Before-Write Enforcement

Before performing any edit, check that the file was read in the current session:

```typescript
const lastRead = context.readFileState.get(absolutePath)

if (!lastRead && old_string !== '') {
  return {
    content: 'File has not been read yet. Read it first before writing to it.',
    isError: true,
  }
}
```

The `old_string !== ''` exception allows new file creation without a prior read — there's nothing to read if the file doesn't exist yet.

After confirming the file was read, check that it hasn't been modified since:

```typescript
const stats = await stat(absolutePath).catch(() => null)
if (stats && lastRead && stats.mtimeMs > lastRead.timestamp) {
  return {
    content:
      'File has been modified since it was last read. ' +
      'Read it again before making edits.',
    isError: true,
  }
}
```

This catches the case where the user has their editor open and saves a file between the model's read and edit. Without this check, the model's edit would silently overwrite the user's manual changes.

## The String-Replacement Core

The actual edit is a `String.prototype.replace()` call, but with several layers of normalization applied first. The most important is quote normalization: the model cannot generate curly (typographic) quotes — `"` `"` `'` `'` — because they're not in its output character set for code contexts. But source files sometimes contain them, particularly in documentation strings or files that were edited in word processors. If a file has `"Hello"` and the model provides `"Hello"` as `old_string`, the exact match fails.

The fix is `findActualString`, which tries the literal match first, then falls back to searching with quotes normalized in both directions:

```typescript
function normalizeQuotes(str: string): string {
  return str
    .replaceAll('\u2018', "'").replaceAll('\u2019', "'")  // left/right single
    .replaceAll('\u201C', '"').replaceAll('\u201D', '"')  // left/right double
}

function findActualString(fileContent: string, searchString: string): string | null {
  // Exact match — fast path, covers >99% of cases
  if (fileContent.includes(searchString)) {
    return searchString
  }

  // Quote-normalized fallback
  const normalizedSearch = normalizeQuotes(searchString)
  const normalizedFile = normalizeQuotes(fileContent)
  const index = normalizedFile.indexOf(normalizedSearch)

  if (index !== -1) {
    // Return the actual characters from the file (preserving original quote style)
    return fileContent.substring(index, index + searchString.length)
  }

  return null
}
```

When a quote-normalized match succeeds, `preserveQuoteStyle` applies the original file's curly quotes to the `new_string` as well, so the edit doesn't accidentally convert the file's typographic quotes to straight ASCII:

```typescript
function preserveQuoteStyle(
  oldString: string,
  actualOldString: string,
  newString: string,
): string {
  if (oldString === actualOldString) return newString  // no normalization happened

  const hasCurlyDouble = actualOldString.includes('\u201C') || actualOldString.includes('\u201D')
  const hasCurlySingle = actualOldString.includes('\u2018') || actualOldString.includes('\u2019')

  if (!hasCurlyDouble && !hasCurlySingle) return newString

  // Re-apply curly quotes to the replacement text
  let result = newString
  if (hasCurlyDouble) result = applyCurlyDoubleQuotes(result)
  if (hasCurlySingle) result = applyCurlySingleQuotes(result)
  return result
}
```

Two small helpers complete the quote-conversion functions referenced above. Add them alongside `normalizeQuotes` in `FileEditTool.ts`:

```typescript
function applyCurlyDoubleQuotes(s: string): string {
  return s.replace(/(?<=\s|^)"([^"]*)"/g, '\u201C$1\u201D')
}

function applyCurlySingleQuotes(s: string): string {
  return s.replace(/(?<=\s|^)'([^']*)'/g, '\u2018$1\u2019')
}
```

With `findActualString` and `preserveQuoteStyle` in place, the edit execution is straightforward:

```typescript
import { z } from 'zod'
import { readFile, writeFile, stat } from 'fs/promises'
import { expandPath } from '../utils/path.js'
import type { Tool } from './Tool.js'

function isENOENT(e: unknown): boolean {
  return e instanceof Error && 'code' in e && (e as NodeJS.ErrnoException).code === 'ENOENT'
}

export const FileEditTool: Tool<typeof editInputSchema> = {
  name: 'Edit',
  description: 'Edit a file by replacing a specific string with new content',
  inputSchema: editInputSchema,

  isConcurrencySafe: () => false,
  checkPermissions:  async () => 'ask',

  async call(input, context) {
    const { file_path, old_string, new_string, replace_all } = input
    const absolutePath = expandPath(file_path)

    // Read-before-write check
    const lastRead = context.readFileState.get(absolutePath)
    if (!lastRead && old_string !== '') {
      return { content: 'File has not been read yet. Read it first.', isError: true }
    }

    // Load current content
    let currentContent: string
    try {
      currentContent = await readFile(absolutePath, 'utf8')
    } catch (e) {
      if (isENOENT(e) && old_string === '') {
        // New file creation
        currentContent = ''
      } else {
        throw e
      }
    }

    // Staleness check
    const stats = await stat(absolutePath).catch(() => null)
    if (stats && lastRead && stats.mtimeMs > lastRead.timestamp) {
      return { content: 'File modified since last read. Read it again first.', isError: true }
    }

    // Find the string to replace (with quote normalization)
    const actualOldString = old_string === ''
      ? ''
      : findActualString(currentContent, old_string)

    if (actualOldString === null) {
      return { content: `String not found in file:\n${old_string}`, isError: true }
    }

    // Check for multiple matches when replace_all is false
    if (old_string !== '' && !replace_all) {
      const matches = currentContent.split(actualOldString).length - 1
      if (matches > 1) {
        return {
          content:
            `Found ${matches} occurrences of the search string. ` +
            `Set replace_all to true to replace all, or provide more ` +
            `surrounding context to make the match unique.`,
          isError: true,
        }
      }
    }

    const actualNewString = preserveQuoteStyle(old_string, actualOldString, new_string)

    // Apply the replacement
    let updatedContent: string
    if (old_string === '') {
      updatedContent = new_string
    } else {
      updatedContent = replace_all
        ? currentContent.replaceAll(actualOldString, () => actualNewString)
        : currentContent.replace(actualOldString, () => actualNewString)
    }

    // Write to disk
    await writeFile(absolutePath, updatedContent, 'utf8')

    // Update readFileState so the next edit doesn't fail the staleness check
    const newStats = await stat(absolutePath)
    context.readFileState.set(absolutePath, {
      content: updatedContent,
      timestamp: newStats.mtimeMs,
    })

    return {
      content: `File ${absolutePath} updated successfully.`,
    }
  },
}
```

The `() => actualNewString` function wrapper in `replace()` and `replaceAll()` is necessary because JavaScript's `String.replace()` interprets `$1`, `$$`, and `$&` as special replacement patterns in the replacement string. Wrapping the replacement in a function bypasses that interpretation — if `new_string` contains a `$` character (common in TypeScript template literals or regex patterns), the literal string is used instead of triggering a capture group substitution.

## Multiple Match Error

The multiple-match check deserves its own discussion. When the model provides `old_string: 'return null'` and the file contains that string in three different functions, a simple `replace()` modifies only the first occurrence — which may not be the one the model intended. A `replace_all` would change all three, which is also wrong if the intent was surgical.

The right behavior is to tell the model about the ambiguity and ask it to provide more context. "Found 3 occurrences" lets the model expand its `old_string` to include the surrounding function signature, making the match unique. This self-correcting loop is why the error message includes the count — the model's retry will have the information it needs to make the match unambiguous.

## Registering the Tools

Add both tools to the registry in `src/tools/index.ts` from Chapter 9:

```typescript
// src/tools/index.ts — updated getAllTools()
import { EchoTool }     from './EchoTool.js'
import { FileReadTool } from './FileReadTool.js'
import { FileEditTool } from './FileEditTool.js'

export function getAllTools() {
  return [
    EchoTool,
    FileReadTool,
    FileEditTool,
  ]
}
```

The `QueryEngine` from Chapter 9 passes the result of `getAllTools()` to `toolsToAPIFormat()` which generates the JSON schemas for the API. From this turn forward, the model can issue `Read` and `Edit` tool calls — and every tool call goes through the same permission pipeline and validation logic you built in Chapter 9.

## Testing the Flow

Send a message that requires file operations:

```
bun run src/cli.ts "read src/types.ts and add a comment at the top explaining the file"
```

The model will issue a `Read` tool call to fetch `src/types.ts`. The tool returns the file contents with line numbers. The model reads the current content, generates an `Edit` call with the exact first line as `old_string` and the commented version as `new_string`. The edit tool confirms `src/types.ts` was read, verifies the string exists, applies the replacement, and updates `readFileState`. The model receives a success result and confirms the change.

The read-before-write enforcement and staleness checks are invisible when everything goes right. They surface exactly when they're needed: when a file gets modified between the model's read and edit, or when the model tries to edit a file it hasn't seen. In both cases, the model gets an actionable error message that lets it correct its approach without user intervention.
