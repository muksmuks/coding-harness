# Chapter 30: LSP Client Integration

When the assistant reads a TypeScript file and sees `response.data.items.map(...)`, it knows only what the characters say. It does not know that `data` is `ApiResponse<PaginatedResult>`, that `items` is `readonly Item[]`, that `Item` is defined in `src/types/catalog.ts` at line 47, or that the method signature of `map` in this context requires a callback that returns `string`. A human developer knows all of this because the IDE's language server computed it. The language server sits in the background, parsing every file, building a symbol table, tracking imports, and answering queries about any position in any file in milliseconds.

An LSP client gives the assistant access to the same symbol table. Instead of inferring types from context, the assistant can ask the language server what the type is. Instead of guessing where a function is defined, it can call go-to-definition and get the exact file and line. Instead of re-reading files to find usages, it can call find-references and get a complete list. The language server already did the work; the LSP client is just the interface to retrieve the results.

## The Language Server Protocol

LSP defines a JSON-RPC 2.0 protocol between an editor (the client) and a language server (the server). The client is the assistant; the server is a language-specific process — `typescript-language-server`, `rust-analyzer`, `pylsp`, `gopls`, or any of the hundreds of others — running as a child process or connecting over a TCP socket.

Every LSP message is a JSON object with a `jsonrpc: "2.0"` field plus either a `method` field (request or notification) or a `result`/`error` field (response). Requests have an `id` that the response echoes back for correlation. Notifications have no `id` and expect no response.

The handshake is fixed: the client sends `initialize` with its capabilities, the server replies with its own capabilities, and the client sends `initialized` (a notification) to confirm. After that, both sides can send requests and notifications in either direction. The server pushes diagnostic notifications (`textDocument/publishDiagnostics`) to the client unprompted; the client sends requests like `textDocument/hover` whenever it needs symbol information.

## Starting a Language Server

`LspClient` manages the lifecycle of a language server process. It spawns the server, handles the initialize handshake, and exposes typed methods for each LSP request:

```typescript
export class LspClient {
  private process: ChildProcess | null = null
  private nextId = 1
  private pending = new Map<number, {
    resolve: (value: unknown) => void
    reject: (reason: Error) => void
  }>()
  private diagnostics = new Map<string, LspDiagnostic[]>()
  private buffer = ''
  private initialized = false

  async start(serverCommand: string, serverArgs: string[], cwd: string): Promise<void> {
    this.process = spawn(serverCommand, serverArgs, {
      cwd,
      stdio: ['pipe', 'pipe', 'pipe'],
    })

    this.process.stdout!.on('data', (chunk: Buffer) => this.handleData(chunk))
    this.process.stderr!.on('data', (chunk: Buffer) => {
      // Language servers log to stderr; suppress unless debug mode is active
      if (isDebugMode()) process.stderr.write(chunk)
    })

    this.process.on('exit', (code) => {
      for (const { reject } of this.pending.values()) {
        reject(new Error(`Language server exited with code ${code}`))
      }
      this.pending.clear()
      this.initialized = false
    })

    await this.initialize(cwd)
  }

  private async initialize(rootPath: string): Promise<void> {
    const result = await this.request('initialize', {
      processId: process.pid,
      rootUri: pathToFileUri(rootPath),
      capabilities: CLIENT_CAPABILITIES,
      initializationOptions: {},
    })

    const serverCapabilities = (result as { capabilities: LspServerCapabilities }).capabilities
    this.serverCapabilities = serverCapabilities

    this.notify('initialized', {})
    this.initialized = true
  }
}
```

`CLIENT_CAPABILITIES` declares what the client supports. Advertising capabilities the client does not actually use is harmless — the server just offers those features and the client ignores them. But advertising capabilities the client cannot handle causes problems: some servers send notifications the client must respond to when those capabilities are declared. The safe approach is to declare only the capabilities the client actively uses:

```typescript
const CLIENT_CAPABILITIES: LspClientCapabilities = {
  textDocument: {
    hover: { contentFormat: ['markdown', 'plaintext'] },
    definition: { linkSupport: false },
    references: {},
    publishDiagnostics: { relatedInformation: true, versionSupport: false },
    synchronization: {
      didOpen: true,
      didChange: true,
      didClose: true,
    },
  },
  workspace: {
    workspaceFolders: true,
    fileOperations: {},
  },
}
```

`hover.contentFormat: ['markdown', 'plaintext']` tells the server to return hover text as Markdown when possible. TypeScript and Rust language servers both return Markdown with syntax-highlighted type signatures. The markdown format feeds directly into the assistant's context without any conversion.

## The Message Framing Layer

LSP messages are framed with HTTP-style headers over a raw byte stream. Each message is preceded by `Content-Length: N\r\n\r\n` where N is the UTF-8 byte count of the JSON body. The client reads bytes until it has a complete header, extracts the content length, then reads exactly that many more bytes for the body:

```typescript
private handleData(chunk: Buffer): void {
  this.buffer += chunk.toString('utf-8')

  while (true) {
    const headerEnd = this.buffer.indexOf('\r\n\r\n')
    if (headerEnd === -1) break

    const header = this.buffer.slice(0, headerEnd)
    const lengthMatch = header.match(/Content-Length:\s*(\d+)/i)
    if (!lengthMatch) {
      this.buffer = this.buffer.slice(headerEnd + 4)
      continue
    }

    const contentLength = parseInt(lengthMatch[1]!, 10)
    const bodyStart = headerEnd + 4
    const bodyEnd = bodyStart + contentLength

    // Check if we have received the full message body yet
    if (this.buffer.length < bodyEnd) break

    const body = this.buffer.slice(bodyStart, bodyEnd)
    this.buffer = this.buffer.slice(bodyEnd)

    try {
      const message = JSON.parse(body) as LspMessage
      this.handleMessage(message)
    } catch {
      // Malformed JSON from the server; skip it
    }
  }
}

private handleMessage(message: LspMessage): void {
  if ('id' in message && (message as LspResponse).result !== undefined) {
    const pending = this.pending.get((message as LspResponse).id as number)
    if (pending) {
      this.pending.delete((message as LspResponse).id as number)
      pending.resolve((message as LspResponse).result)
    }
  } else if ('id' in message && (message as LspErrorResponse).error !== undefined) {
    const pending = this.pending.get((message as LspErrorResponse).id as number)
    if (pending) {
      this.pending.delete((message as LspErrorResponse).id as number)
      pending.reject(new Error((message as LspErrorResponse).error.message))
    }
  } else if ('method' in message) {
    this.handleNotification(message as LspNotification)
  }
}
```

The buffer accumulation loop handles the case where the operating system delivers TCP data in chunks that do not align with message boundaries. A large hover response might arrive in three `data` events; the loop waits until the full `Content-Length` is buffered before parsing.

`handleNotification` routes server-to-client notifications. The most important one is `textDocument/publishDiagnostics`:

```typescript
private handleNotification(message: LspNotification): void {
  switch (message.method) {
    case 'textDocument/publishDiagnostics': {
      const params = message.params as LspPublishDiagnosticsParams
      const filePath = fileUriToPath(params.uri)
      if (params.diagnostics.length > 0) {
        this.diagnostics.set(filePath, params.diagnostics)
      } else {
        this.diagnostics.delete(filePath)
      }
      this.emit('diagnostics', filePath, params.diagnostics)
      break
    }
    case 'window/logMessage':
    case 'window/showMessage':
      // Server log messages; suppress unless debug mode is active
      break
  }
}
```

The `diagnostics` map is updated on every `publishDiagnostics` notification. When a file is error-free, the server sends an empty array — the explicit delete ensures stale diagnostics are cleared rather than persisted forever.

## Document Synchronization

The language server builds its symbol table by reading files. It cannot read from disk on every query because the editor might have unsaved changes. Instead, the client notifies the server when files are opened, changed, and closed, keeping the server's view of each file synchronized with the client's.

`openDocument` tells the server to start tracking a file. The server reads the full content on open and stores it in memory:

```typescript
async openDocument(filePath: string): Promise<void> {
  const content = await fs.readFile(filePath, 'utf-8')

  this.notify('textDocument/didOpen', {
    textDocument: {
      uri: pathToFileUri(filePath),
      languageId: detectLanguageId(filePath),
      version: 1,
      text: content,
    },
  })

  this.openDocuments.set(filePath, { version: 1, content })
}
```

`detectLanguageId` maps file extensions to LSP language identifiers. TypeScript files become `typescript`, JavaScript becomes `javascript`, Python becomes `python`, Rust becomes `rust`. The language ID lets the server validate that it handles this file type before investing in parsing it.

`updateDocument` sends incremental changes when a file is modified. The simplest implementation sends the full document on every change; a production implementation sends only the changed ranges to reduce message size:

```typescript
async updateDocument(filePath: string, newContent: string): Promise<void> {
  const doc = this.openDocuments.get(filePath)
  if (!doc) {
    await this.openDocument(filePath)
    return
  }

  const newVersion = doc.version + 1
  this.openDocuments.set(filePath, { version: newVersion, content: newContent })

  this.notify('textDocument/didChange', {
    textDocument: {
      uri: pathToFileUri(filePath),
      version: newVersion,
    },
    contentChanges: [{ text: newContent }],
  })
}

async closeDocument(filePath: string): Promise<void> {
  this.openDocuments.delete(filePath)
  this.notify('textDocument/didClose', {
    textDocument: { uri: pathToFileUri(filePath) },
  })
}
```

The `version` number is a monotonically increasing counter the server uses to detect out-of-order updates. If two `didChange` notifications arrive with the same version, the server knows something went wrong. In practice this doesn't happen with a single-client session, but the version field is required by the protocol regardless.

## Hover

Hover is the most useful LSP feature for the assistant. At any position in a file, hover returns the type signature, documentation, and source location of the symbol under the cursor. For a language like TypeScript with complex generic types, the hover response contains information the assistant could not infer by reading source text alone.

```typescript
async hover(filePath: string, line: number, character: number): Promise<LspHover | null> {
  if (!this.serverCapabilities?.hoverProvider) return null

  const result = await this.request('textDocument/hover', {
    textDocument: { uri: pathToFileUri(filePath) },
    position: { line: line - 1, character },
  })

  if (!result) return null

  const hover = result as LspHoverResult
  const content = typeof hover.contents === 'string'
    ? hover.contents
    : Array.isArray(hover.contents)
      ? hover.contents.map((c) => typeof c === 'string' ? c : c.value).join('\n')
      : hover.contents.value

  return {
    content,
    range: hover.range,
  }
}
```

LSP line numbers are zero-indexed; the rest of the codebase uses one-indexed lines throughout. The `line - 1` conversion happens at the boundary and nowhere else — the LSP client always converts to zero-indexed on the way in and converts back to one-indexed on the way out, so callers never see LSP's indexing convention.

The `contents` field of a hover result is annoyingly polymorphic. It can be a string, an array of strings or `MarkedString` objects, or a `MarkupContent` object with a `kind` and `value`. The normalization above collapses all three into one plain string. When the server returns Markdown (the common case for TypeScript and Rust), the result is valid Markdown that can be included directly in the assistant's context.

## Go-to-Definition

Go-to-definition returns the file and line range where a symbol is defined. The assistant uses this to retrieve the definition source directly, giving it more context than the symbol table alone can provide:

```typescript
async definition(filePath: string, line: number, character: number): Promise<LspLocation[] | null> {
  if (!this.serverCapabilities?.definitionProvider) return null

  const result = await this.request('textDocument/definition', {
    textDocument: { uri: pathToFileUri(filePath) },
    position: { line: line - 1, character },
  })

  if (!result) return null

  // Result is Location | Location[] | LocationLink[]
  const locations = Array.isArray(result) ? result : [result]

  return locations.map((loc) => {
    if ('targetUri' in loc) {
      // LocationLink format
      return {
        filePath: fileUriToPath(loc.targetUri),
        startLine: loc.targetRange.start.line + 1,
        endLine: loc.targetRange.end.line + 1,
      }
    }
    return {
      filePath: fileUriToPath(loc.uri),
      startLine: loc.range.start.line + 1,
      endLine: loc.range.end.line + 1,
    }
  })
}
```

A definition query can return multiple results — method overloads, re-exports, or declaration/implementation pairs in TypeScript's `.d.ts`/`.ts` distinction. The assistant typically wants the first result, but having the full list allows it to check whether the definition is in a `.d.ts` type declaration file (indicating a third-party library) versus a `.ts` source file (project code it can modify).

## Find References

Find-references returns every location that references a symbol. This is what the assistant calls when it needs to understand what code would be affected by a change:

```typescript
async references(
  filePath: string,
  line: number,
  character: number,
  includeDeclaration: boolean = false,
): Promise<LspLocation[] | null> {
  if (!this.serverCapabilities?.referencesProvider) return null

  const result = await this.request('textDocument/references', {
    textDocument: { uri: pathToFileUri(filePath) },
    position: { line: line - 1, character },
    context: { includeDeclaration },
  })

  if (!result || !Array.isArray(result)) return null

  return (result as LspReferenceResult[]).map((loc) => ({
    filePath: fileUriToPath(loc.uri),
    startLine: loc.range.start.line + 1,
    endLine: loc.range.end.line + 1,
  }))
}
```

`includeDeclaration: false` excludes the symbol's own definition from the results — usually the assistant already knows where the definition is and wants to find all the places that use it, not the definition again. Setting it to `true` includes the declaration, which is useful when the caller wants the complete set of all occurrences for a rename operation.

## Diagnostics

Diagnostics do not require a request — the server pushes them automatically after each `didChange` notification, once it has re-analyzed the file. The client accumulates them in its `diagnostics` map and exposes a synchronous read:

```typescript
getDiagnostics(filePath: string): LspDiagnostic[] {
  return this.diagnostics.get(filePath) ?? []
}

getAllDiagnostics(): Map<string, LspDiagnostic[]> {
  return new Map(this.diagnostics)
}

getErrorCount(): number {
  let count = 0
  for (const diags of this.diagnostics.values()) {
    count += diags.filter((d) => d.severity === LspDiagnosticSeverity.Error).length
  }
  return count
}
```

The LSP diagnostic severity scale runs from 1 (Error) to 4 (Hint). The assistant treats severity 1 and 2 (Error and Warning) as significant; severity 3 (Information) and 4 (Hint) are available but typically too noisy to inject into the context automatically.

Each diagnostic includes a `range`, a `message`, an optional `code` (the error number the compiler reports), and optional `relatedInformation` — a list of other locations in other files that are relevant to understanding the error. TypeScript's "cannot find name" diagnostics, for example, include related information pointing to the closest match the compiler found. Rust's borrow checker errors include related information showing where the conflicting borrow began. These cross-file pointers are more useful for the assistant than the primary diagnostic location alone.

## The LspContextBuilder

Raw LSP results are structured data. The assistant needs text. `LspContextBuilder` converts LSP query results into natural-language context blocks that the query engine injects alongside the user's prompt:

```typescript
export class LspContextBuilder {
  constructor(private readonly client: LspClient) {}

  async buildContextForFile(filePath: string): Promise<string> {
    const diagnostics = this.client.getDiagnostics(filePath)
    const parts: string[] = []

    if (diagnostics.length > 0) {
      const errors = diagnostics.filter((d) => d.severity === LspDiagnosticSeverity.Error)
      const warnings = diagnostics.filter((d) => d.severity === LspDiagnosticSeverity.Warning)

      if (errors.length > 0) {
        parts.push(`## Compiler errors in ${path.basename(filePath)}`)
        for (const d of errors) {
          parts.push(`- Line ${d.range.start.line + 1}: ${d.message}${d.code ? ` [${d.code}]` : ''}`)
          if (d.relatedInformation) {
            for (const ri of d.relatedInformation) {
              const riPath = fileUriToPath(ri.location.uri)
              parts.push(
                `  → ${path.relative(process.cwd(), riPath)}:${ri.location.range.start.line + 1}: ${ri.message}`
              )
            }
          }
        }
      }

      if (warnings.length > 0) {
        parts.push(`## Warnings in ${path.basename(filePath)}`)
        for (const d of warnings) {
          parts.push(`- Line ${d.range.start.line + 1}: ${d.message}`)
        }
      }
    }

    return parts.join('\n')
  }

  async buildContextForSymbol(
    filePath: string,
    line: number,
    character: number,
  ): Promise<string> {
    const parts: string[] = []

    const [hoverResult, definitionResult] = await Promise.all([
      this.client.hover(filePath, line, character),
      this.client.definition(filePath, line, character),
    ])

    if (hoverResult) {
      parts.push('## Symbol type\n' + hoverResult.content)
    }

    if (definitionResult && definitionResult.length > 0) {
      const def = definitionResult[0]!
      const relPath = path.relative(process.cwd(), def.filePath)
      parts.push(`## Defined in\n${relPath}:${def.startLine}`)

      // If the definition is in the project (not a .d.ts), include the definition source
      if (!def.filePath.endsWith('.d.ts')) {
        try {
          const defContent = await readLines(def.filePath, def.startLine, Math.min(def.endLine, def.startLine + 20))
          parts.push('```\n' + defContent + '\n```')
        } catch {
          // File might not be readable; skip the source inclusion
        }
      }
    }

    return parts.join('\n\n')
  }
}
```

`buildContextForFile` builds context at the file level — the diagnostic list for the whole file. `buildContextForSymbol` builds context at the symbol level — type information and definition source for a specific position. Both return Markdown strings that drop cleanly into the system prompt injection that chapter 29's bridge context builder produces.

The hover and definition calls in `buildContextForSymbol` run in parallel with `Promise.all`. Both are read-only queries that have no dependency on each other, so there is no reason to wait for one before starting the other.

## File Watching

Language servers react to file changes on disk in addition to `didChange` notifications. When the assistant creates a new file, deletes a file, or renames one, the language server needs to know so it can update its import resolution, project graph, and cross-file type checking.

The LSP workspace file notifications cover this:

```typescript
async notifyFileCreated(filePath: string): Promise<void> {
  if (!this.serverCapabilities?.workspace?.fileOperations?.didCreate) return
  this.notify('workspace/didCreateFiles', {
    files: [{ uri: pathToFileUri(filePath) }],
  })
}

async notifyFileDeleted(filePath: string): Promise<void> {
  if (!this.serverCapabilities?.workspace?.fileOperations?.didDelete) return

  if (this.openDocuments.has(filePath)) {
    await this.closeDocument(filePath)
  }

  this.notify('workspace/didDeleteFiles', {
    files: [{ uri: pathToFileUri(filePath) }],
  })
}

async notifyFileRenamed(oldPath: string, newPath: string): Promise<void> {
  if (!this.serverCapabilities?.workspace?.fileOperations?.didRename) return

  this.notify('workspace/didRenameFiles', {
    files: [{ oldUri: pathToFileUri(oldPath), newUri: pathToFileUri(newPath) }],
  })
}
```

Each notification is guarded by a capability check — not all language servers support file operation notifications. The TypeScript language server does; simpler servers for languages with less sophisticated module resolution may not. Skipping the notification when the server doesn't support it prevents sending a method the server will respond to with an error.

The `PostToolUse` hook (from chapter 26) is the natural place to call these notifications. After `FileEditTool` writes a new file, the hook fires and calls `notifyFileCreated`. After `BashTool` runs a command that moves files, the hook fires and the LSP client learns about the change. The language server stays synchronized with the filesystem as the assistant works.

## Integrating with the Query Engine

The LSP client integrates with the query engine at two points: context injection before a turn, and symbol lookup during a turn.

Context injection happens in `buildTurnContext`, which the query engine calls before each API request. When the LSP client is active and the user's current file is open, `buildTurnContext` appends the file's diagnostic context to the system prompt:

```typescript
export async function buildTurnContext(
  appState: AppState,
  lspClient: LspClient | null,
): Promise<string> {
  if (!lspClient) return ''

  const currentFile = appState.currentFile
  if (!currentFile) return ''

  const builder = new LspContextBuilder(lspClient)

  try {
    return await builder.buildContextForFile(currentFile)
  } catch {
    return ''
  }
}
```

Symbol lookup during a turn is exposed as a tool — `LspHoverTool` — that the model can call explicitly when it wants type information for a specific position:

```typescript
export const LspHoverTool: Tool = {
  name: 'lsp_hover',
  description:
    'Get the type signature and documentation for a symbol at a specific position in a file. ' +
    'Use this when you need to know the exact type of a variable, function parameter, or return value.',
  inputSchema: z.object({
    file: z.string().describe('Absolute path to the file'),
    line: z.number().int().positive().describe('1-indexed line number'),
    character: z.number().int().nonneg().describe('0-indexed character offset'),
  }),
  async execute(input, context) {
    const lspClient = context.appState.lspClient
    if (!lspClient) {
      return { type: 'text', text: 'LSP client is not active for this session.' }
    }

    // Ensure the file is open in the language server
    if (!lspClient.isDocumentOpen(input.file)) {
      await lspClient.openDocument(input.file)
    }

    const builder = new LspContextBuilder(lspClient)
    const context_text = await builder.buildContextForSymbol(input.file, input.line, input.character)

    return {
      type: 'text',
      text: context_text || 'No type information available at this position.',
    }
  },
}
```

The model uses `lsp_hover` when it is about to modify code that involves a type it does not understand from reading the source. It reads the file, spots a symbol it needs to understand, calls `lsp_hover` with the file path and position, and gets back the full type signature. This is cheaper than reading all the type's definition files manually and more accurate than inferring the type from context.

## Starting the Right Language Server

Not every project uses the same language server. `detectLanguageServer` inspects the project root to determine which server to start:

```typescript
export async function detectLanguageServer(cwd: string): Promise<{
  command: string
  args: string[]
} | null> {
  const checks: Array<{
    marker: string
    command: string
    args: string[]
  }> = [
    {
      marker: 'tsconfig.json',
      command: 'typescript-language-server',
      args: ['--stdio'],
    },
    {
      marker: 'Cargo.toml',
      command: 'rust-analyzer',
      args: [],
    },
    {
      marker: 'pyproject.toml',
      command: 'pylsp',
      args: [],
    },
    {
      marker: 'go.mod',
      command: 'gopls',
      args: [],
    },
  ]

  for (const check of checks) {
    const markerPath = path.join(cwd, check.marker)
    try {
      await fs.access(markerPath)
      // Verify the server binary is on PATH before committing to it
      const which = await execa('which', [check.command]).catch(() => null)
        ?? await execa('where', [check.command]).catch(() => null)
      if (which) return { command: check.command, args: check.args }
    } catch {
      continue
    }
  }

  return null
}
```

The `which`/`where` check before returning a server configuration prevents the session from failing at startup due to a missing binary. If `tsconfig.json` is present but `typescript-language-server` is not installed, `detectLanguageServer` returns `null` and the assistant starts without LSP rather than crashing. The assistant logs a one-line warning: "LSP unavailable: typescript-language-server not found. Install with: npm install -g typescript-language-server typescript"

For projects with multiple language files — a TypeScript frontend and a Go backend in the same repository — the detection picks one server based on which marker appears first in the check list. Running multiple language servers simultaneously is architecturally possible (the `LspClient` class could be instantiated twice) but not the default behavior; most queries are scoped to the file the assistant is currently working on.

## Shutdown

The language server must be shut down cleanly. An abrupt kill leaves stale index files on disk that some servers (rust-analyzer in particular) treat as corrupted and rebuild from scratch on next startup.

`stop` sends the LSP shutdown sequence:

```typescript
async stop(): Promise<void> {
  if (!this.process || !this.initialized) {
    this.process?.kill()
    return
  }

  try {
    // LSP protocol requires: request 'shutdown', then notify 'exit'
    await Promise.race([
      this.request('shutdown', null),
      new Promise((_, reject) =>
        setTimeout(() => reject(new Error('shutdown timeout')), 3000)
      ),
    ])
    this.notify('exit', null)
  } catch {
    // Timeout or already dead; force kill
  }

  this.process.kill()
  this.process = null
  this.initialized = false
  this.openDocuments.clear()
  this.diagnostics.clear()
}
```

The `shutdown` request tells the server to prepare for exit — flush caches, write index files, clean up temporary data. The server replies when ready, and the client follows with the `exit` notification, which tells the server to terminate its process. The three-second timeout handles a server that is hung or has already crashed; in that case the client falls through to `process.kill()` directly.

`stop` is called from the session's `SessionEnd` hook (chapter 26), ensuring clean shutdown whenever the assistant's session terminates — whether the user types `/exit`, presses Ctrl+C, or closes the terminal window.

## What the Model Sees

After integration, a query about a TypeScript function the model is about to modify produces a context block like this, injected automatically before the user's prompt reaches the model:

```
## Compiler errors in auth.ts
- Line 47: Argument of type 'string | undefined' is not assignable to parameter of type 'string'. [2345]
  → src/types/user.ts:12: 'userId' is declared here

## Symbol type
```typescript
function getUserById(userId: string): Promise<User | null>
```
Fetches the user record for `userId` from the database. Returns `null` if no user exists with that ID. Throws `DatabaseError` if the connection fails.

## Defined in
src/db/users.ts:34
```typescript
export async function getUserById(userId: string): Promise<User | null> {
  return db.query('SELECT * FROM users WHERE id = $1', [userId])
    .then(rows => rows[0] ?? null)
}
```
```

The model reads this before reading the user's prompt. It knows the exact error, its location, and the related type that caused it. It knows the function signature, its documentation, its definition source, and where that definition lives. None of this required reading additional files explicitly — the language server already computed it.

The effect on the quality of the assistant's edits is significant. Type errors that would require tracing through multiple files to understand are resolved immediately from the context block. Functions are called with the right argument types. Return values are handled according to their actual types. The assistant behaves more like a developer who has worked in the codebase for months than one who is reading it for the first time.
