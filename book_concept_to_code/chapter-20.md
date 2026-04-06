# Chapter 20: MCP — Loading Tools from External Servers

Every tool built so far is compiled into the assistant itself. Adding a new capability means writing TypeScript, shipping a new release, and waiting for users to update. The Model Context Protocol (MCP) breaks that constraint: it defines a standard JSON-RPC interface that any external process can implement to expose tools, and a standard client that the assistant uses to discover and call them. A user who wants GitHub integration, database access, or browser automation can connect a pre-built MCP server rather than waiting for those tools to be built into the assistant directly.

MCP is a protocol, not a library. The `@modelcontextprotocol/sdk` package implements the protocol — providing typed client and server classes, transport implementations, and message schemas — but the protocol itself could be implemented in any language. An MCP server written in Python, Go, or Rust exposes the same `ListTools`, `CallTool`, and `ListResources` JSON-RPC methods as one written in TypeScript. The client doesn't care what language the server is written in.

## Transport Types

MCP defines three core transports for how the client and server communicate:

**stdio** is the simplest. The client spawns the server as a child process and communicates via the process's stdin and stdout. The client writes JSON-RPC messages to stdin; the server responds by writing to stdout; stderr is captured for logging but not interpreted as protocol messages. This is the right transport for local servers — it requires no network configuration, inherits the user's environment, and the server's lifecycle is tied to the client process.

**SSE (Server-Sent Events)** connects to a server running at an HTTP endpoint. The client makes an HTTP POST to send messages and receives responses via a long-lived SSE stream. This transport is for remote servers — hosted services that multiple users or applications can share.

**Streamable HTTP** is the modern replacement for SSE, supporting bidirectional streaming over a single HTTP connection. It's the right choice for new remote server implementations.

Each transport has a corresponding configuration schema:

```typescript
const McpStdioServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('stdio').optional(),  // optional for backwards compatibility
    command: z.string().min(1),
    args: z.array(z.string()).default([]),
    env: z.record(z.string(), z.string()).optional(),
  })
)

const McpSSEServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('sse'),
    url: z.string(),
    headers: z.record(z.string(), z.string()).optional(),
    oauth: McpOAuthConfigSchema().optional(),
  })
)

const McpHTTPServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('http'),
    url: z.string(),
    headers: z.record(z.string(), z.string()).optional(),
    oauth: McpOAuthConfigSchema().optional(),
  })
)

type McpServerConfig =
  | McpStdioServerConfig
  | McpSSEServerConfig
  | McpHTTPServerConfig
  // ... other transport types
```

The union is discriminated on `type`. When `type` is missing, the configuration is treated as `stdio` — maintaining backwards compatibility with older config formats that didn't include an explicit transport type field.

Users configure MCP servers in the settings JSON files. The format is a record where keys are server names and values are transport configs:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..." }
    },
    "postgres": {
      "type": "http",
      "url": "https://mcp.example.com/postgres"
    }
  }
}
```

## Connecting to a Server

`connectToServer` takes a server name and its scoped configuration and returns an `MCPServerConnection` — a discriminated union of possible states:

```typescript
type MCPServerConnection =
  | ConnectedMCPServer    // type: 'connected' — active and ready
  | FailedMCPServer       // type: 'failed' — connection attempt failed
  | NeedsAuthMCPServer    // type: 'needs-auth' — requires OAuth flow
  | PendingMCPServer      // type: 'pending' — connecting
  | DisabledMCPServer     // type: 'disabled' — explicitly disabled in settings

type ConnectedMCPServer = {
  client: Client
  name: string
  type: 'connected'
  capabilities: ServerCapabilities
  serverInfo?: { name: string; version: string }
  instructions?: string
  config: ScopedMcpServerConfig
  cleanup: () => Promise<void>
}
```

The connection logic creates the appropriate transport, instantiates a `Client` from the MCP SDK, and calls `client.connect(transport)`. For stdio servers, this spawns the subprocess. For remote servers, this establishes the HTTP or SSE connection.

```typescript
const connectToServer = memoize(async (
  name: string,
  serverRef: ScopedMcpServerConfig,
): Promise<MCPServerConnection> => {
  let transport

  if (serverRef.type === 'stdio' || !serverRef.type) {
    transport = new StdioClientTransport({
      command: serverRef.command,
      args: serverRef.args,
      env: { ...subprocessEnv(), ...serverRef.env } as Record<string, string>,
      stderr: 'pipe',  // capture stderr for logging, not protocol
    })
  } else if (serverRef.type === 'sse') {
    transport = new SSEClientTransport(new URL(serverRef.url), {
      authProvider,
      fetch: wrapFetchWithTimeout(fetch),
      requestInit: { headers: { 'User-Agent': getMCPUserAgent() } },
    })
  } else if (serverRef.type === 'http') {
    transport = new StreamableHTTPClientTransport(new URL(serverRef.url), {
      authProvider,
      fetch: wrapFetchWithTimeout(fetch),
    })
  }

  const client = new Client(
    { name: 'claude-code', version: VERSION },
    { capabilities: { roots: {}, elicitation: {} } }
  )

  // Respond to ListRoots requests — tells the server where the project is
  client.setRequestHandler(ListRootsRequestSchema, async () => ({
    roots: [{ uri: `file://${getOriginalCwd()}` }]
  }))

  // Race connection against a timeout
  await Promise.race([
    client.connect(transport),
    new Promise((_, reject) => setTimeout(
      () => reject(new Error(`Connection timed out`)),
      getConnectionTimeoutMs()
    ))
  ])

  const capabilities = client.getServerCapabilities()
  const instructions = client.getInstructions()

  return {
    type: 'connected',
    client,
    name,
    capabilities: capabilities ?? {},
    instructions: truncateInstructions(instructions),
    config: serverRef,
    cleanup: () => client.close(),
  }
})
```

The function is memoized on the server name and config. Calling it twice with the same arguments returns the same connection rather than opening a duplicate. The memoize cache is cleared when a connection drops — the `client.onclose` handler invalidates the entry so the next call reconnects.

The `ListRoots` response is worth noting. MCP servers can ask what directories they have access to, and the client answers with the current working directory as a `file://` URI. This allows servers to scope their behavior to the project — a filesystem server can list only files under the project root rather than the entire filesystem.

The `elicitation: {}` in the capabilities declaration tells connecting servers that this client supports the elicitation protocol. Without declaring this capability, servers will not send elicitation requests even if they support them.

## Tool Discovery and Naming

After a successful connection, the client calls `listTools()` on the SDK to get the server's tool list:

```typescript
const toolsResult: ListToolsResult = await client.listTools()
```

The result is an array of tool descriptors — name, description, and input JSON Schema. Each becomes an `MCPTool` instance registered in the tool registry under a fully qualified name that encodes both the server and tool:

```typescript
function buildMcpToolName(serverName: string, toolName: string): string {
  return `mcp__${normalizeNameForMCP(serverName)}__${normalizeNameForMCP(toolName)}`
}
```

`normalizeNameForMCP` converts any characters outside `[a-zA-Z0-9_-]` to underscores. A server named `my-github-server` with a tool named `create.issue` becomes `mcp__my-github-server__create_issue`. The `mcp__` prefix distinguishes MCP tools from built-in tools in the permission system, and the double-underscore `__` separates the three parts.

This naming convention is how permission rules work with MCP. A deny rule of `mcp__github__create_issue` targets one specific tool. A deny rule of `mcp__github` (without a third segment) targets all tools from the `github` server. The permission matching code checks both forms:

```typescript
function toolMatchesRule(tool, rule): boolean {
  const nameForMatch = getToolNameForPermissionCheck(tool)
  // Direct match
  if (rule.ruleValue.toolName === nameForMatch) return true
  // Server-level match: rule "mcp__server1" matches tool "mcp__server1__tool1"
  const ruleInfo = mcpInfoFromString(rule.ruleValue.toolName)
  const toolInfo = mcpInfoFromString(nameForMatch)
  return (
    ruleInfo !== null && toolInfo !== null &&
    (ruleInfo.toolName === undefined || ruleInfo.toolName === '*') &&
    ruleInfo.serverName === toolInfo.serverName
  )
}
```

## Calling MCP Tools

`MCPTool` is the `Tool` implementation that wraps every discovered MCP tool. Its `call()` method dispatches to the MCP SDK's `callTool` method:

```typescript
export class MCPTool implements Tool {
  constructor(
    private readonly serverName: string,
    private readonly toolDescriptor: { name: string; description: string; inputSchema: object },
    private readonly getClient: () => Client | null,
  ) {}

  get name(): string {
    return buildMcpToolName(this.serverName, this.toolDescriptor.name)
  }

  async call(input: unknown, context: ToolUseContext): Promise<ToolResult> {
    const client = this.getClient()
    if (!client) {
      return { error: `MCP server "${this.serverName}" is not connected` }
    }

    const result = await client.callTool(
      { name: this.toolDescriptor.name, arguments: input as Record<string, unknown> },
      CallToolResultSchema,
      { signal: context.abortController.signal, timeout: getMcpToolTimeoutMs() },
    )

    if (result.isError) {
      throw new McpToolCallError(formatMcpErrorContent(result.content))
    }

    return { output: formatMcpContent(result.content) }
  }
}
```

`callTool` sends a JSON-RPC `tools/call` request to the server and awaits the response. The response is an array of content blocks — text, images, or embedded resources. The assistant formats these into the tool result that gets added to the conversation.

Images in MCP results receive special handling. The client checks the MIME type, resizes if the image is larger than the model's preferred dimensions, and encodes as base64 for the API. Tools that return large binary blobs — PDF files, audio, video — get persisted to a temp file and the result contains a path reference rather than inline data.

Tool descriptions from MCP servers are capped at 2048 characters. OpenAPI-generated MCP servers have been observed dumping 15-60KB of endpoint documentation into `tool.description` — the API sends all tool descriptions to the model for every turn, and unbounded descriptions would inflate context window usage significantly.

## In-Process Servers

Some MCP servers are close enough to the assistant's own logic that spawning them as a subprocess is wasteful. The in-process transport pattern avoids the subprocess by running the server's logic directly in the same Node process:

```typescript
type InProcessServer = {
  connect(transport: Transport): Promise<void>
  close(): Promise<void>
}
```

`createLinkedTransportPair` returns two transport objects connected to each other through in-memory queues — messages sent on one side arrive on the other:

```typescript
const [clientTransport, serverTransport] = createLinkedTransportPair()
await inProcessServer.connect(serverTransport)
transport = clientTransport  // pass to the MCP Client as normal
```

From the `Client`'s perspective, the in-process server looks identical to a remote server — it still exchanges JSON-RPC messages via a `Transport` interface. The only difference is that message dispatch happens through function calls rather than serialized network I/O. This eliminates the ~65ms process spawn cost and the ~325 MB memory overhead of a separate Node process.

The Chrome integration and Computer Use features use this pattern. The MCP server code lives in a separate package, but it runs in-process and connects through the linked transport pair.

## OAuth for Remote Servers

Remote MCP servers — SSE and HTTP transport types — may require authentication. The MCP SDK defines an `OAuthClientProvider` interface for handling the OAuth 2.0 flow. The `ClaudeAuthProvider` implementation stores tokens in the secure storage from Chapter 19 and handles token refresh:

```typescript
class ClaudeAuthProvider implements OAuthClientProvider {
  private readonly storageKey: string

  constructor(
    private readonly serverName: string,
    private readonly serverConfig: McpSSEServerConfig | McpHTTPServerConfig,
  ) {
    this.storageKey = `mcp_oauth_${serverName}`
  }

  async tokens(): Promise<OAuthTokens | undefined> {
    const storage = getSecureStorage()
    const data = await storage.readAsync()
    return data?.[this.storageKey] as OAuthTokens | undefined
  }

  async saveTokens(tokens: OAuthTokens): Promise<void> {
    const storage = getSecureStorage()
    const data = (await storage.readAsync()) ?? {}
    data[this.storageKey] = tokens
    storage.update(data)
  }
}
```

When the SDK's HTTP transport receives a 401 from the server, it calls the auth provider's `authorize()` method, which opens the OAuth authorization URL in the user's browser and waits for the callback. The callback port is a local HTTP server that the auth provider starts temporarily:

```typescript
async authorize(): Promise<void> {
  const { authorizationUrl, codeVerifier } = await this.buildAuthorizationUrl()
  await openBrowser(authorizationUrl)
  const code = await this.waitForCallback(this.callbackPort)
  const tokens = await this.exchangeCodeForTokens(code, codeVerifier)
  await this.saveTokens(tokens)
}
```

The connection attempt that received the 401 returns a `NeedsAuthMCPServer` connection rather than a `ConnectedMCPServer`. The user sees a prompt telling them to complete the OAuth flow. Once they do, the connection is retried and transitions to `ConnectedMCPServer`.

An auth needs cache prevents repeated auth prompts during the 15-minute window after a `needs-auth` result. If the user hasn't completed the OAuth flow, subsequent connection attempts skip the process immediately rather than spawning another browser tab.

## Elicitation: Interactive Parameter Filling

Some MCP tools need information that isn't available in the model's input — a file path to save to, a confirmation before a destructive operation, credentials for a service. The elicitation protocol allows MCP servers to request input from the user during a tool call, pausing the tool execution until the user responds.

The server sends an `elicitation/create` request with a message and optionally a JSON Schema describing the expected input:

```typescript
type ElicitRequestParams =
  | {
      mode: 'form'
      message: string
      requestedSchema: JSONSchema
    }
  | {
      mode: 'url'
      message: string
      url: string
      elicitationId: string
    }
```

In `form` mode, the UI renders a form based on the JSON Schema and the user fills it in. In `url` mode, the server provides a URL to open — typically an OAuth authorization page or an external configuration wizard — and waits for the user to complete the flow before the tool call resumes.

`registerElicitationHandler` attaches the handler to the MCP client after connection:

```typescript
export function registerElicitationHandler(
  client: Client,
  serverName: string,
  setAppState: (fn: (prev: AppState) => AppState) => void,
): void {
  client.setRequestHandler(ElicitRequestSchema, async (request, extra) => {
    // Check if hooks can handle this without user interaction
    const hookResponse = await runElicitationHooks(serverName, request.params, extra.signal)
    if (hookResponse) return hookResponse

    // Otherwise, show UI and wait for user response
    const response = new Promise<ElicitResult>(resolve => {
      setAppState(prev => ({
        ...prev,
        elicitation: {
          queue: [...prev.elicitation.queue, {
            serverName,
            params: request.params,
            respond: (result: ElicitResult) => resolve(result),
            signal: extra.signal,
          }]
        }
      }))
    })

    return response
  })
}
```

The `elicitation.queue` in app state is the signal to the UI layer. When the queue is non-empty, the UI renders the pending elicitation — a form for `form` mode, a browser-open button for `url` mode. The user's response is passed to the `respond` callback, which resolves the promise, which sends the response back to the MCP server. The tool call then continues.

Elicitation hooks allow programmatic responses without user interaction. A hook that knows the right database password can provide it immediately; the UI only shows if no hook handles the request. This is how MCP tools can be used in headless automation contexts where interactive prompts aren't available — hooks supply the answers.

## Batched Connection with Concurrency Control

At startup, the assistant connects to all configured MCP servers. Connecting to 30 servers sequentially would add 30 × 30ms = 900ms to startup time. Connecting all 30 in parallel would overwhelm the system's file descriptor limit and potentially spawn too many subprocesses simultaneously. The right approach is bounded concurrency: process servers in batches.

```typescript
const LOCAL_BATCH_SIZE = 3   // stdio servers — limited by process spawning
const REMOTE_BATCH_SIZE = 20 // HTTP/SSE servers — limited by file descriptors

const [localServers, remoteServers] = partition(servers, isLocalMcpServer)

await pMap(localServers, connectWithRetry, { concurrency: LOCAL_BATCH_SIZE })
await pMap(remoteServers, connectWithRetry, { concurrency: REMOTE_BATCH_SIZE })
```

`pMap` from the `p-map` package processes an iterable with bounded concurrency — it keeps `concurrency` promises in flight simultaneously, starting the next one as each completes. The local batch size is smaller because spawning a Node subprocess is heavier than opening an HTTP connection — each child process needs file descriptors, a memory footprint, and an event loop.

Failed connections don't fail the batch. Each server connects independently; a server that can't be reached produces a `FailedMCPServer` result. The tools from failed servers are simply absent from the registry rather than causing the entire startup to fail.

## Tools Enter the Registry

After all connections complete, `MCPTool` instances are appended to the tool registry alongside the built-in tools. The system prompt is updated to include any server instructions, and the API receives an updated tool list for the next request.

The server's `instructions` field — a free-form string describing what the server does and when to use its tools — gets prepended to the system prompt when the server is connected. OpenAPI-generated servers often include endpoint documentation here; the 2048-character cap prevents this from overwhelming the model's context. A typical instructions string might be:

```
This server provides access to the GitHub API. Use create_issue to file new bugs,
list_pull_requests to see open PRs, and merge_pull_request to complete code reviews.
```

These instructions appear in the system prompt in a format like:

```
## MCP Server: github
This server provides access to the GitHub API. Use create_issue...

Available tools: mcp__github__create_issue, mcp__github__list_pull_requests, ...
```

The model reads the instructions and tool list together, which is how it knows what the tools do before it decides to call them. The Zod validation and tool definition mechanics from Chapters 17–18 apply to MCP tools exactly as they do to built-in tools — the `MCPTool` wrapper implements the same `Tool` interface, so permission checks, input validation, and result formatting all work identically regardless of whether the underlying tool is compiled in or loaded from an external server.
