# Chapter 29: Bridging to VS Code and JetBrains

The terminal is not where most developers spend their time. They live in an IDE — a window with an editor on the left, a file tree on the right, diagnostics underlined in red, and a dozen other panels arranged around the code they are trying to understand. Running the assistant in a separate terminal window while the editor is open is workable, but it misses most of the value: the IDE knows which file is open, which lines are selected, what the compiler thinks of the current state of the code. None of that reaches the assistant unless the user copies and pastes it by hand.

The bridge solves this. It is a bidirectional IPC channel between the IDE extension and the running assistant process. The IDE extension sends prompts and context. The assistant sends streamed responses and tool call notifications. The result is an assistant that knows what the user is looking at, can act on it directly, and shows its output inside the IDE rather than in a separate window.

## The Bridge Protocol

The bridge is not HTTP and not WebSocket. It is a line-delimited JSON protocol over a Unix domain socket (or a named pipe on Windows). Each message is one JSON object on one line, terminated by `\n`. The choice of a domain socket over a TCP port avoids port conflicts, avoids binding to a network interface, and means the bridge is automatically inaccessible to remote hosts.

Every message has a `type` field that identifies it:

```typescript
type BridgeMessageType =
  | 'prompt'          // IDE → assistant: user submitted a prompt
  | 'context'         // IDE → assistant: push additional context
  | 'cancel'          // IDE → assistant: abort current turn
  | 'ping'            // IDE → assistant: health check
  | 'response_chunk'  // assistant → IDE: streaming response token
  | 'response_end'    // assistant → IDE: turn complete
  | 'tool_start'      // assistant → IDE: a tool call began
  | 'tool_end'        // assistant → IDE: a tool call finished
  | 'error'           // assistant → IDE: a turn-level error
  | 'pong'            // assistant → IDE: ping reply
```

Messages from the IDE to the assistant are called requests. Messages from the assistant to the IDE are called events. A `prompt` request starts a turn; the assistant replies with zero or more `response_chunk` events followed by exactly one `response_end` event. A `cancel` request aborts the current turn; the assistant replies with a `response_end` that includes `{ aborted: true }`. A `ping` always gets a `pong` immediately, regardless of whether a turn is in progress.

The protocol is stateful in one direction: the assistant can push events to the IDE without the IDE having sent a request. `tool_start` and `tool_end` events arrive unsolicited during a turn. The IDE renders them as inline status in its panel — "Running BashTool…" followed by the result — without the IDE needing to poll.

## The Socket Server

The assistant starts a bridge server whenever it is launched in a mode that supports IDE integration. `startBridgeServer` opens the socket, accepts connections, and routes messages through the same query engine that handles terminal input:

```typescript
export async function startBridgeServer(options: {
  queryEngine: QueryEngine
  appState: AppState
  onRequest: (req: BridgePromptRequest) => Promise<void>
}): Promise<{ socketPath: string; close: () => void }> {
  const socketPath = getBridgeSocketPath()

  // Remove stale socket from a previous session that crashed
  try {
    await fs.unlink(socketPath)
  } catch {
    // Not an error if it doesn't exist
  }

  const server = net.createServer((socket) => {
    const rl = readline.createInterface({ input: socket, crlfDelay: Infinity })

    rl.on('line', async (line) => {
      let msg: unknown
      try {
        msg = JSON.parse(line)
      } catch {
        writeEvent(socket, { type: 'error', message: 'invalid JSON' })
        return
      }

      await handleBridgeMessage(msg, socket, options)
    })

    socket.on('error', () => rl.close())
    socket.on('close', () => rl.close())
  })

  await new Promise<void>((resolve, reject) =>
    server.listen(socketPath, resolve).on('error', reject)
  )

  // Restrict socket to owner only
  await fs.chmod(socketPath, 0o600)

  return {
    socketPath,
    close: () => server.close(),
  }
}
```

`getBridgeSocketPath` returns a path under the user's temp directory named after the current session ID: `$TMPDIR/claude-bridge-<session-id>.sock`. The session ID is included so that multiple Claude Code processes running simultaneously each have their own socket. The IDE extension discovers the correct socket by reading a small registry file — `~/.claude/bridge-sessions.json` — that the assistant updates on start and clears on exit.

`fs.chmod(socketPath, 0o600)` restricts the socket to the owner. Other processes on the same machine — including other users' processes — cannot connect to it. This is the primary security boundary: commands that arrive over the bridge execute with the same permissions as the running assistant, so only the user who started the assistant should be able to send commands to it.

## The Bridge Sessions Registry

When the assistant starts a bridge server, it writes an entry into `~/.claude/bridge-sessions.json`:

```typescript
export type BridgeSessionEntry = {
  sessionId: string
  socketPath: string
  pid: number
  cwd: string
  startedAt: string
}

export async function registerBridgeSession(entry: BridgeSessionEntry): Promise<void> {
  const registryPath = getBridgeRegistryPath()
  let sessions: BridgeSessionEntry[] = []

  try {
    const raw = await fs.readFile(registryPath, 'utf-8')
    const parsed = JSON.parse(raw)
    if (Array.isArray(parsed)) {
      sessions = parsed
    }
  } catch {
    // No registry yet
  }

  // Remove stale entries for processes that no longer exist
  sessions = sessions.filter((s) => {
    try {
      process.kill(s.pid, 0)
      return true
    } catch {
      return false
    }
  })

  sessions.push(entry)
  await fs.writeFile(registryPath, JSON.stringify(sessions, null, 2), 'utf-8')
}
```

`process.kill(pid, 0)` does not send a signal — it checks whether the process exists. Sessions for dead processes (previous crashes) are pruned from the registry before the new entry is added. The IDE extension reads this registry file on startup and on each reconnect attempt to discover which assistant processes are running and which socket to connect to.

The registry is keyed by `cwd` for the IDE's purpose: an IDE extension in VS Code wants to connect to the assistant that is running in the same working directory as the open workspace. When the extension opens a workspace at `/home/user/myproject`, it reads the registry, finds the entry whose `cwd` is `/home/user/myproject`, and connects to that socket.

## Handling a Prompt Request

When a `prompt` message arrives over the bridge, `handleBridgeMessage` parses it and calls into the query engine:

```typescript
const BridgePromptRequestSchema = z.object({
  type: z.literal('prompt'),
  id: z.string(),
  text: z.string(),
  context: z.object({
    file: z.string().optional(),
    selection: z.object({
      startLine: z.number(),
      endLine: z.number(),
      text: z.string(),
    }).optional(),
    diagnostics: z.array(z.object({
      file: z.string(),
      line: z.number(),
      severity: z.enum(['error', 'warning', 'info', 'hint']),
      message: z.string(),
      code: z.string().optional(),
    })).optional(),
    symbols: z.array(z.object({
      name: z.string(),
      kind: z.string(),
      location: z.string(),
    })).optional(),
  }).optional(),
})
```

The `context` object carries the IDE's knowledge about what the user is looking at. `file` is the currently open file path. `selection` includes the selected text and its line range. `diagnostics` is the list of compiler errors and warnings the IDE's language server has reported for the current file. `symbols` is the set of symbol definitions in scope at the cursor position.

Before the prompt reaches the query engine, `buildBridgeSystemContext` converts this structured context into a natural language injection that appends to the system prompt for the turn:

```typescript
export function buildBridgeSystemContext(
  context: BridgePromptRequest['context'],
): string {
  if (!context) return ''

  const parts: string[] = []

  if (context.file) {
    parts.push(`The user is currently viewing: ${context.file}`)
  }

  if (context.selection) {
    parts.push(
      `Selected lines ${context.selection.startLine}–${context.selection.endLine}:\n` +
      '```\n' + context.selection.text + '\n```'
    )
  }

  if (context.diagnostics && context.diagnostics.length > 0) {
    const lines = context.diagnostics.map(
      (d) => `  ${d.severity.toUpperCase()} ${d.file}:${d.line} — ${d.message}${d.code ? ` (${d.code})` : ''}`
    )
    parts.push('Active diagnostics:\n' + lines.join('\n'))
  }

  if (context.symbols && context.symbols.length > 0) {
    const lines = context.symbols.map((s) => `  ${s.kind} ${s.name} at ${s.location}`)
    parts.push('Symbols in scope:\n' + lines.join('\n'))
  }

  return parts.join('\n\n')
}
```

This injected context means the user does not need to describe what they are looking at. "Fix this" sent from the IDE with a selection of ten broken lines is equivalent to pasting those lines into the terminal and typing "fix this" — but automatic, and grounded in the IDE's current state rather than whatever the user last copied.

## Streaming Responses Back

The query engine produces responses as an async generator of `AssistantEvent` objects. The bridge server subscribes to this generator and maps each event to the wire protocol:

```typescript
async function streamResponseToBridge(
  socket: net.Socket,
  requestId: string,
  events: AsyncGenerator<AssistantEvent>,
): Promise<void> {
  try {
    for await (const event of events) {
      if (!socket.writable) break

      switch (event.type) {
        case 'text_delta':
          writeEvent(socket, {
            type: 'response_chunk',
            id: requestId,
            delta: event.text,
          })
          break

        case 'tool_start':
          writeEvent(socket, {
            type: 'tool_start',
            id: requestId,
            toolName: event.toolName,
            toolUseId: event.toolUseId,
            input: event.input,
          })
          break

        case 'tool_end':
          writeEvent(socket, {
            type: 'tool_end',
            id: requestId,
            toolUseId: event.toolUseId,
            output: event.output,
            isError: event.isError,
          })
          break
      }
    }

    writeEvent(socket, { type: 'response_end', id: requestId, aborted: false })
  } catch (err) {
    writeEvent(socket, {
      type: 'error',
      id: requestId,
      message: (err as Error).message,
    })
  }
}

function writeEvent(socket: net.Socket, event: object): void {
  if (socket.writable) {
    socket.write(JSON.stringify(event) + '\n')
  }
}
```

Each `response_chunk` carries a delta — only the new characters since the last chunk, not the accumulated response. The IDE extension appends deltas to its output panel in order. If chunks arrive faster than the UI renders them, the extension buffers and flushes on animation frames rather than blocking the socket read.

`tool_start` and `tool_end` events bracket each tool call. The IDE can render them as collapsible inline annotations: "Read src/utils.ts" with a toggle to show the file content that came back. This is the same information the terminal UI shows in its streaming output, re-expressed in the IDE's visual language.

## The VS Code Extension

The VS Code extension lives outside the assistant's codebase — it is a separate npm package published to the VS Code Marketplace. It connects to the bridge socket at startup and exposes the assistant through VS Code's command and webview APIs.

The extension's entry point registers a webview panel and a set of VS Code commands:

```typescript
export function activate(context: vscode.ExtensionContext): void {
  const bridge = new BridgeClient()

  context.subscriptions.push(
    vscode.commands.registerCommand('claude.open', () => {
      AssistantPanel.createOrShow(context.extensionUri, bridge)
    }),

    vscode.commands.registerCommand('claude.askAboutSelection', async () => {
      const editor = vscode.window.activeTextEditor
      if (!editor) return

      const selection = editor.selection
      const text = editor.document.getText(selection)
      if (!text) {
        vscode.window.showWarningMessage('Select some code first.')
        return
      }

      const prompt = await vscode.window.showInputBox({
        prompt: 'Ask about selection',
        placeHolder: 'What does this do? / Fix this / Explain the bug here',
      })

      if (!prompt) return

      AssistantPanel.createOrShow(context.extensionUri, bridge)
      await bridge.sendPrompt(prompt, buildContext(editor, selection))
    }),

    vscode.commands.registerCommand('claude.explainDiagnostic', async (diagnostic: vscode.Diagnostic) => {
      const editor = vscode.window.activeTextEditor
      if (!editor) return

      AssistantPanel.createOrShow(context.extensionUri, bridge)
      await bridge.sendPrompt(
        `Explain this error and how to fix it: ${diagnostic.message}`,
        buildContext(editor, null, [diagnostic]),
      )
    }),
  )

  // Connect to whatever bridge session matches the open workspace
  bridge.connectToWorkspace(vscode.workspace.workspaceFolders?.[0]?.uri.fsPath ?? '')
}
```

`buildContext` reads the current editor state and constructs a `BridgePromptRequest['context']` object:

```typescript
function buildContext(
  editor: vscode.TextEditor,
  selection: vscode.Selection | null,
  diagnostics?: vscode.Diagnostic[],
): BridgePromptRequest['context'] {
  const file = editor.document.uri.fsPath

  const ctx: BridgePromptRequest['context'] = { file }

  if (selection && !selection.isEmpty) {
    ctx.selection = {
      startLine: selection.start.line + 1,
      endLine: selection.end.line + 1,
      text: editor.document.getText(selection),
    }
  }

  if (diagnostics && diagnostics.length > 0) {
    ctx.diagnostics = diagnostics.map((d) => ({
      file,
      line: d.range.start.line + 1,
      severity: (['error', 'warning', 'info', 'hint'] as const)[d.severity],
      message: d.message,
      code: typeof d.code === 'object' ? String(d.code.value) : String(d.code ?? ''),
    }))
  } else {
    // Include all diagnostics for the current file automatically
    const allDiagnostics = vscode.languages
      .getDiagnostics(editor.document.uri)
      .filter((d) => d.severity <= vscode.DiagnosticSeverity.Warning)

    if (allDiagnostics.length > 0) {
      ctx.diagnostics = allDiagnostics.map((d) => ({
        file,
        line: d.range.start.line + 1,
        severity: (['error', 'warning', 'info', 'hint'] as const)[d.severity],
        message: d.message,
        code: typeof d.code === 'object' ? String(d.code.value) : String(d.code ?? ''),
      }))
    }
  }

  return ctx
}
```

Including diagnostics automatically is a small decision with a large effect. When a user asks "why doesn't this compile?" in the IDE, the extension sends the compiler errors without the user having to describe them. The assistant reads the `diagnostics` array in the injected context and knows exactly what TypeScript or the Java compiler reported, at which line, with which error code.

## The BridgeClient

The VS Code extension's `BridgeClient` manages the connection lifecycle. It reads the bridge sessions registry, connects to the correct socket for the workspace, and handles reconnection when the assistant restarts:

```typescript
export class BridgeClient extends EventEmitter {
  private socket: net.Socket | null = null
  private rl: readline.Interface | null = null
  private reconnectTimer: ReturnType<typeof setTimeout> | null = null

  async connectToWorkspace(cwd: string): Promise<void> {
    const sessions = await readBridgeSessions()
    const entry = sessions.find((s) => s.cwd === cwd || cwd.startsWith(s.cwd + '/'))

    if (!entry) {
      this.emit('status', 'disconnected')
      this.scheduleReconnect(cwd)
      return
    }

    await this.connectToSocket(entry.socketPath, cwd)
  }

  private async connectToSocket(socketPath: string, cwd: string): Promise<void> {
    this.socket?.destroy()

    const socket = new net.Socket()

    socket.on('error', () => {
      this.emit('status', 'disconnected')
      this.scheduleReconnect(cwd)
    })

    socket.on('close', () => {
      this.emit('status', 'disconnected')
      this.scheduleReconnect(cwd)
    })

    await new Promise<void>((resolve, reject) => {
      socket.connect(socketPath, resolve)
      socket.once('error', reject)
    })

    this.socket = socket
    this.rl = readline.createInterface({ input: socket, crlfDelay: Infinity })
    this.rl.on('line', (line) => this.handleEvent(JSON.parse(line)))

    this.emit('status', 'connected')
  }

  private scheduleReconnect(cwd: string): void {
    if (this.reconnectTimer) return
    this.reconnectTimer = setTimeout(() => {
      this.reconnectTimer = null
      this.connectToWorkspace(cwd)
    }, 3000)
  }

  async sendPrompt(
    text: string,
    context?: BridgePromptRequest['context'],
  ): Promise<void> {
    if (!this.socket?.writable) {
      throw new Error('Not connected to assistant')
    }
    const msg: BridgePromptRequest = {
      type: 'prompt',
      id: crypto.randomUUID(),
      text,
      context,
    }
    this.socket.write(JSON.stringify(msg) + '\n')
  }

  private handleEvent(event: BridgeEvent): void {
    this.emit('event', event)
  }
}
```

`scheduleReconnect` uses a three-second timer rather than an exponential backoff because the expected reconnect scenario is the user closing and re-opening the assistant in the terminal — a few seconds of downtime, not a multi-minute outage. If the user explicitly closes the assistant, the extension stays disconnected and shows a "Launch assistant" button in its panel; it doesn't poll indefinitely.

The `EventEmitter` pattern lets the webview panel subscribe to `event` emissions and update its UI without the client needing to know about the panel. Multiple panels could subscribe simultaneously — a chat panel and a status bar both receive the same events.

## The Webview Panel

VS Code's webview API renders an HTML page inside the IDE. The assistant's panel is a React application bundled into the extension that talks back to the extension host (the Node.js environment running the extension code) through VS Code's `postMessage` bridge:

```typescript
export class AssistantPanel {
  private static instance: AssistantPanel | undefined
  private readonly panel: vscode.WebviewPanel
  private readonly bridge: BridgeClient

  static createOrShow(
    extensionUri: vscode.Uri,
    bridge: BridgeClient,
  ): AssistantPanel {
    if (AssistantPanel.instance) {
      AssistantPanel.instance.panel.reveal(vscode.ViewColumn.Two)
      return AssistantPanel.instance
    }

    const panel = vscode.window.createWebviewPanel(
      'claudeAssistant',
      'Claude',
      vscode.ViewColumn.Two,
      {
        enableScripts: true,
        localResourceRoots: [vscode.Uri.joinPath(extensionUri, 'dist')],
        retainContextWhenHidden: true,
      },
    )

    return new AssistantPanel(panel, bridge)
  }

  private constructor(panel: vscode.WebviewPanel, bridge: BridgeClient) {
    this.panel = panel
    this.bridge = bridge

    panel.webview.html = this.getWebviewHtml()

    // Forward bridge events into the webview
    bridge.on('event', (event) => {
      panel.webview.postMessage({ source: 'bridge', event })
    })

    bridge.on('status', (status) => {
      panel.webview.postMessage({ source: 'status', status })
    })

    // Handle messages from the webview
    panel.webview.onDidReceiveMessage((msg) => {
      if (msg.type === 'prompt') {
        bridge.sendPrompt(msg.text, msg.context)
      } else if (msg.type === 'cancel') {
        bridge.sendCancel()
      }
    })

    panel.onDidDispose(() => {
      AssistantPanel.instance = undefined
    })

    AssistantPanel.instance = this
  }
}
```

`retainContextWhenHidden: true` keeps the webview's JavaScript running even when the panel is not visible. Without this flag, VS Code unloads the webview when the user switches to another panel, losing the conversation state. The flag costs some memory but means switching tabs and switching back shows the full conversation history without any reload flicker.

The webview receives all bridge events through `postMessage` and renders them as a conversation view. `response_chunk` events append text to the last assistant message. `tool_start` and `tool_end` events render as inline status items between messages. `response_end` marks the last message as complete and re-enables the input field.

## JetBrains Support

JetBrains IDEs (IntelliJ IDEA, PyCharm, WebStorm, GoLand) use a different extension model — plugins are JVM applications written in Kotlin or Java, not Node.js processes. The bridge protocol is IDE-agnostic, so the JetBrains plugin connects to the same socket with the same line-delimited JSON messages. The protocol layer is identical; only the plugin implementation differs.

The JetBrains plugin's socket client is a Kotlin coroutine that reads lines from the socket and dispatches them to the plugin's tool windows:

```kotlin
class BridgeClient(private val project: Project) {
    private var socket: Socket? = null
    private val scope = CoroutineScope(Dispatchers.IO + SupervisorJob())

    fun connect(socketPath: String) {
        scope.launch {
            try {
                val sock = Socket()
                sock.connect(UnixDomainSocketAddress.of(socketPath))
                socket = sock
                val reader = sock.getInputStream().bufferedReader()
                var line = reader.readLine()
                while (line != null) {
                    val event = Json.decodeFromString<BridgeEvent>(line)
                    withContext(Dispatchers.EDT) {
                        handleEvent(event)
                    }
                    line = reader.readLine()
                }
            } catch (e: Exception) {
                scheduleReconnect()
            }
        }
    }

    fun sendPrompt(text: String, context: BridgeContext?) {
        scope.launch {
            val msg = BridgePromptRequest(
                type = "prompt",
                id = UUID.randomUUID().toString(),
                text = text,
                context = context,
            )
            socket?.getOutputStream()?.writer()?.apply {
                write(Json.encodeToString(msg) + "\n")
                flush()
            }
        }
    }

    private fun handleEvent(event: BridgeEvent) {
        when (event) {
            is BridgeEvent.ResponseChunk -> AssistantToolWindow.appendDelta(project, event.delta)
            is BridgeEvent.ResponseEnd -> AssistantToolWindow.finishResponse(project)
            is BridgeEvent.ToolStart -> AssistantToolWindow.showToolStatus(project, event.toolName)
            is BridgeEvent.ToolEnd -> AssistantToolWindow.hideToolStatus(project, event.toolUseId)
            is BridgeEvent.Error -> AssistantToolWindow.showError(project, event.message)
            else -> {}
        }
    }
}
```

`UnixDomainSocketAddress.of(socketPath)` requires Java 16+, which all current JetBrains IDEs run on. On Windows, the JetBrains plugin uses a named pipe path instead, matching the same socket path convention the assistant uses on Windows.

The JetBrains plugin registers a tool window that hosts the conversation view, and registers IDE actions for "Ask Claude" and "Explain selection" that map to the same `sendPrompt` calls the VS Code extension makes. From the assistant's perspective, a VS Code prompt and a JetBrains prompt are identical: same bridge protocol, same context object shape, same streaming response format.

## Security: What the Bridge Can and Cannot Do

Every prompt that arrives over the bridge executes with the same permissions as the assistant session. A bridge client that sends a `prompt` message saying "delete everything in src/" will get the same permission prompt the terminal would show — the bridge does not bypass the permission system.

The socket's `0o600` permissions prevent other users from connecting. But a process running as the same user (a malicious npm package running in `postinstall`, for example) could read the bridge registry and connect to the socket. The bridge is therefore not a security boundary between the assistant and the user's own processes — it is a convenience API for trusted IDE extensions, not an isolation mechanism.

The registry file is world-readable by default because multiple processes owned by the same user need to read it. `~/.claude/bridge-sessions.json` should be considered non-sensitive: it contains socket paths and working directories, not credentials. The socket paths themselves are meaningless to an attacker who cannot connect to them, and the `0o600` permissions ensure they cannot.

The assistant validates every `prompt` message against `BridgePromptRequestSchema` before dispatching it. A malformed message is rejected with an `error` event. The context fields are injected as text into the system prompt and go through the same string escaping as any user-provided content — they cannot inject additional tool calls or override the system prompt.

## The Full Flow

End to end, a user who selects three lines in VS Code and presses the "Ask Claude" keybind goes through the following:

1. VS Code fires the `claude.askAboutSelection` command
2. The extension prompts the user for a question in an inline input box
3. The user types "is this thread-safe?" and presses Enter
4. `buildContext` reads the selection, the file path, and the current file's diagnostics
5. `bridge.sendPrompt` serializes a `prompt` message to the socket
6. The assistant's `handleBridgeMessage` receives the line and parses it
7. `buildBridgeSystemContext` converts the context object to a text injection
8. The query engine runs a turn with the injected context and the user's question
9. Each token arrives as a `response_chunk` event over the socket
10. The VS Code extension receives the events and appends them to the webview panel
11. `tool_start` and `tool_end` events appear inline as the assistant reads the file
12. `response_end` arrives; the webview re-enables input

The user sees the assistant's answer appear token by token in the panel beside their code, with tool calls annotated inline, without having left the IDE and without having to paste any context by hand.
