# Chapter 9 — Tool Use and Function Calling

> **What you will build in this chapter:**
> `src/tools/index.ts`, `src/tools/EchoTool.ts`, and an updated `src/query.ts`
> that detects `tool_use` blocks, executes the matching tool, and feeds the
> result back to the model so it can continue reasoning.
>
> **TypeScript concepts introduced:** generic constraints, `z.infer<T>`,
> `Promise.all` for concurrent async operations, mapped object types
>
> **End of chapter:** the assistant calls a real tool, sees its result, and
> produces a final answer that uses the information the tool returned.

---

## 9.1 How Tool Calling Works

When you send tools to the API, Claude can choose to use one instead of replying with text. The response arrives in the stream as a `tool_use` content block with a name, an ID, and a JSON input object. Your code runs the tool, packages the result in a `tool_result` block, appends it as a user message, and calls the API again. Claude reads the result and continues — either producing a final answer or calling another tool.

This is the full cycle:

```
You:     "how many lines does src/main.ts have?"
Claude:  [tool_use]  name: "ReadFile"  input: { path: "src/main.ts" }
Tool:    "42 lines"
Claude:  "src/main.ts has 42 lines."
```

Three messages flow through this exchange — user, assistant (with tool call), user (with tool result) — and then a final assistant message with the answer. The loop can repeat many times before Claude is satisfied.

---

## 9.2 The Tool Interface

Every tool is an object that satisfies the `Tool` interface. This chapter uses a simplified version of the full interface from Chapter 1. The mandatory members are:

```typescript
// src/tools/Tool.ts

import { z } from "zod"
import type { Usage } from "../types.js"

// Every Zod schema is a ZodTypeAny — this constraint lets generics work
// with any schema shape without knowing the exact type at definition time.
type AnyZodObject = z.ZodTypeAny

export interface ToolResult {
  content:   string    // text sent back to the model
  isError?:  boolean   // if true, Claude knows the tool failed
}

export interface Tool<TInput extends AnyZodObject = AnyZodObject> {
  // The name Claude uses in tool_use blocks — must be unique
  name: string

  // Zod schema: validates model input AND generates the JSON schema for the API
  inputSchema: TInput

  // Human-readable description injected into the system prompt
  description: string

  // The actual work — runs after validation and permission checks pass
  call(input: z.infer<TInput>): Promise<ToolResult>

  // Can this run in parallel with other read-only tools?
  isConcurrencySafe(input: z.infer<TInput>): boolean

  // Should the user be asked before this runs? "allow" skips the prompt.
  checkPermissions(input: z.infer<TInput>): Promise<"allow" | "deny" | "ask">
}
```

`TInput extends AnyZodObject` is a **generic constraint** — it says the generic parameter `TInput` must be a Zod schema type. This lets TypeScript infer the exact input shape from the schema you provide, so `z.infer<TInput>` in `call()` resolves to the right type without any manual annotation.

`z.infer<TInput>` is Zod's utility for extracting the TypeScript type from a schema. If `inputSchema` is `z.object({ path: z.string() })`, then `z.infer<typeof inputSchema>` is `{ path: string }`. The `call()` function receives that type directly — no casting needed.

---

## 9.3 Converting Schemas to API Format

The API expects tools as JSON schema objects, not Zod schemas. Zod v4 ships a built-in converter:

```typescript
// src/utils/zodToJsonSchema.ts

import { toJSONSchema, type ZodTypeAny } from "zod/v4"

// Cache results — converting the same schema repeatedly is wasteful
const cache = new WeakMap<ZodTypeAny, Record<string, unknown>>()

export function zodToJsonSchema(schema: ZodTypeAny): Record<string, unknown> {
  const hit = cache.get(schema)
  if (hit) return hit
  const result = toJSONSchema(schema) as Record<string, unknown>
  cache.set(schema, result)
  return result
}
```

The `WeakMap` cache is keyed on the schema object itself. When the schema is garbage collected, the cache entry disappears automatically — no manual cleanup needed. This is the same approach used in the Claude Code source (`src/utils/zodToJsonSchema.ts`, lines 1-23).

The conversion produces a standard JSON Schema object that the API can use to validate inputs and communicate the expected shape to Claude:

```typescript
// Given this Zod schema:
const schema = z.object({
  path:     z.string().describe("File path to read"),
  encoding: z.enum(["utf-8", "base64"]).default("utf-8"),
})

// zodToJsonSchema produces:
{
  type: "object",
  properties: {
    path:     { type: "string", description: "File path to read" },
    encoding: { type: "string", enum: ["utf-8", "base64"], default: "utf-8" },
  },
  required: ["path"],
}
```

The `required` array is filled automatically by Zod based on which fields have `.optional()` or `.default()`.

---

## 9.4 Building the Tool Registry

The registry is a plain array. At startup, it is converted to the format the API expects and passed with every request:

```typescript
// src/tools/index.ts

import { z }               from "zod"
import { zodToJsonSchema } from "../utils/zodToJsonSchema.js"
import type { Tool }        from "./Tool.js"

// Import all tools
import { EchoTool }     from "./EchoTool.js"
import { ReadFileTool } from "./ReadFileTool.js"  // added in Chapter 10

export function getAllTools(): Tool[] {
  return [
    EchoTool,
    // ReadFileTool,  — uncomment in Chapter 10
  ]
}

// Convert the registry to the JSON schema format the API requires
export function toolsToAPIFormat(tools: Tool[]) {
  return tools.map(tool => ({
    name:         tool.name,
    description:  tool.description,
    input_schema: zodToJsonSchema(tool.inputSchema),
  }))
}
```

---

## 9.5 Your First Tool: EchoTool

Before building file readers and shell executors, start with a tool that just echoes its input back. It lets you verify the whole tool call cycle works without any real side effects:

```typescript
// src/tools/EchoTool.ts

import { z }          from "zod"
import type { Tool }  from "./Tool.js"

const inputSchema = z.object({
  message: z.string().describe("The message to echo back"),
})

export const EchoTool: Tool<typeof inputSchema> = {
  name:        "Echo",
  description: "Echoes a message back. Use this to test tool calling.",
  inputSchema,

  isConcurrencySafe: () => true,         // reading nothing, changing nothing
  checkPermissions:  async () => "allow", // always safe

  async call({ message }) {
    return { content: `Echo: ${message}` }
  },
}
```

`Tool<typeof inputSchema>` passes the schema's exact type to the generic — TypeScript infers `z.infer<typeof inputSchema>` as `{ message: string }`, so the `call` parameter is typed without any annotation.

---

## 9.6 The tool_use / tool_result Cycle

When the streaming API sends a `tool_use` block, the query loop needs to:

1. Find the matching tool by name
2. Parse and validate the input with the tool's Zod schema
3. Check permissions
4. Call the tool
5. Wrap the result in a `tool_result` block
6. Append it as a user message
7. Call the API again with the updated history

```typescript
// src/tools/executor.ts

import { z }                 from "zod"
import type { Tool, ToolResult } from "./Tool.js"
import type { Message }      from "../types.js"

export interface ToolCallRequest {
  id:    string
  name:  string
  input: unknown
}

export interface ToolCallResponse {
  toolUseId: string
  content:   string
  isError:   boolean
}

export async function executeToolCall(
  request: ToolCallRequest,
  tools:   Tool[],
): Promise<ToolCallResponse> {
  const tool = tools.find(t => t.name === request.name)

  // Tool not found — tell the model clearly
  if (!tool) {
    return {
      toolUseId: request.id,
      content:   `Error: No tool named "${request.name}" is available.`,
      isError:   true,
    }
  }

  // Validate input — the model's JSON must match the schema
  const parsed = tool.inputSchema.safeParse(request.input)
  if (!parsed.success) {
    const msg = parsed.error.issues
      .map(i => `${i.path.join(".")}: ${i.message}`)
      .join(", ")
    return {
      toolUseId: request.id,
      content:   `Error: Invalid input — ${msg}`,
      isError:   true,
    }
  }

  // Check permissions
  const permission = await tool.checkPermissions(parsed.data)
  if (permission === "deny") {
    return {
      toolUseId: request.id,
      content:   `Error: Permission denied for tool "${tool.name}".`,
      isError:   true,
    }
  }

  // Execute the tool
  try {
    const result = await tool.call(parsed.data)
    return {
      toolUseId: request.id,
      content:   result.content,
      isError:   result.isError ?? false,
    }
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error)
    return {
      toolUseId: request.id,
      content:   `Error: ${message}`,
      isError:   true,
    }
  }
}

// Wrap tool results as a user message the API accepts
export function toolResultsToMessage(results: ToolCallResponse[]): Message {
  return {
    role: "user",
    content: results.map(r => ({
      type:        "tool_result" as const,
      tool_use_id: r.toolUseId,
      content:     r.content,
      is_error:    r.isError,
    })),
  }
}
```

The Claude Code source does the same in `src/services/tools/toolExecution.ts`. When validation fails it returns a `tool_result` with `is_error: true` so the model sees what went wrong and can adjust its next attempt rather than receiving a JavaScript exception.

---

## 9.7 Concurrent vs Serial Execution

When Claude requests multiple tools at once, the order of execution matters. A tool that reads a file is safe to run alongside other reads. A tool that writes to disk is not safe to run in parallel with anything.

The `isConcurrencySafe` flag on each tool declares which category it falls into. The orchestrator groups consecutive safe tools into batches and runs each batch appropriately:

```typescript
// src/tools/orchestrator.ts

import type { Tool, ToolCallRequest, ToolCallResponse } from "./Tool.js"
import { executeToolCall } from "./executor.js"

interface Batch {
  concurrent: boolean
  requests:   ToolCallRequest[]
}

function partition(requests: ToolCallRequest[], tools: Tool[]): Batch[] {
  return requests.reduce((batches: Batch[], req) => {
    const tool = tools.find(t => t.name === req.name)
    const safe = tool?.isConcurrencySafe(req.input as any) ?? false

    // If the last batch is also concurrent, append to it
    if (safe && batches.at(-1)?.concurrent) {
      batches.at(-1)!.requests.push(req)
    } else {
      batches.push({ concurrent: safe, requests: [req] })
    }
    return batches
  }, [])
}

export async function runToolCalls(
  requests: ToolCallRequest[],
  tools:    Tool[],
): Promise<ToolCallResponse[]> {
  const results: ToolCallResponse[] = []

  for (const batch of partition(requests, tools)) {
    if (batch.concurrent) {
      // Run all reads in this batch at the same time
      const batchResults = await Promise.all(
        batch.requests.map(req => executeToolCall(req, tools))
      )
      results.push(...batchResults)
    } else {
      // Run destructive tools one at a time, in order
      for (const req of batch.requests) {
        results.push(await executeToolCall(req, tools))
      }
    }
  }

  return results
}
```

`Promise.all` takes an array of promises and resolves when all of them resolve, producing an array of their results in the same order. If any promise rejects, `Promise.all` rejects immediately — which is why `executeToolCall` always resolves (even on error) rather than throwing.

The Claude Code source uses the same partitioning logic in `src/services/tools/toolOrchestration.ts` (`partitionToolCalls`, lines 91-116). The key insight is that consecutive concurrent-safe calls share a batch, but a single non-safe call always gets its own batch and runs alone.

---

## 9.8 The QueryEngine

The `QueryEngine` class owns the conversation. It holds the message history, runs the streaming loop, dispatches tool calls, and yields completed messages to the caller:

```typescript
// src/QueryEngine.ts

import { streamClaude }        from "./api.js"
import { getAllTools,
         toolsToAPIFormat }    from "./tools/index.js"
import { runToolCalls,
         toolResultsToMessage } from "./tools/orchestrator.js"
import type { Message,
              CallOptions,
              ToolCallEvent }   from "./types.js"

export interface EngineConfig {
  model?:   string
  system?:  string
  signal?:  AbortSignal
}

export interface EngineCallbacks {
  onToken?:  (token: string) => void
  onCost?:   (costUSD: number) => void
  onMessage?: (msg: Message) => void
}

export class QueryEngine {
  private messages: Message[] = []
  private tools = getAllTools()
  private config: EngineConfig

  constructor(config: EngineConfig = {}) {
    this.config = config
  }

  // Submit a user prompt — yields each message produced during the turn
  async *submit(
    prompt:    string,
    callbacks: EngineCallbacks = {},
  ): AsyncGenerator<Message, void> {
    const userMessage: Message = { role: "user", content: prompt }
    this.messages = [...this.messages, userMessage]
    callbacks.onMessage?.(userMessage)
    yield userMessage

    while (true) {
      const textParts:  string[]          = []
      const toolCalls:  ToolCallEvent[]   = []
      let   isEndTurn                     = false

      // Stream one turn from Claude
      for await (const event of streamClaude(this.messages, {
        model:     this.config.model,
        system:    this.config.system,
        signal:    this.config.signal,
        tools:     toolsToAPIFormat(this.tools),
      })) {
        switch (event.type) {
          case "text_token":
            textParts.push(event.token)
            callbacks.onToken?.(event.token)
            break
          case "tool_call":
            toolCalls.push(event)
            break
          case "stream_request_end":
            callbacks.onCost?.(event.costUSD)
            break
          case "stream_event":
            if (
              event.event.type === "message_delta" &&
              (event.event as any).delta?.stop_reason === "end_turn"
            ) {
              isEndTurn = true
            }
            break
        }
      }

      // Assemble and record the assistant message
      const assistantMessage: Message = {
        role: "assistant",
        content: [
          ...(textParts.length > 0
            ? [{ type: "text" as const, text: textParts.join("") }]
            : []),
          ...toolCalls.map(tc => ({
            type:  "tool_use" as const,
            id:    tc.id,
            name:  tc.name as any,
            input: tc.input,
          })),
        ],
      }

      this.messages = [...this.messages, assistantMessage]
      callbacks.onMessage?.(assistantMessage)
      yield assistantMessage

      // No tool calls means the model is done
      if (toolCalls.length === 0 || isEndTurn) return

      // Execute the tool calls
      const toolCallRequests = toolCalls.map(tc => ({
        id:    tc.id,
        name:  tc.name,
        input: tc.input,
      }))

      const toolResults   = await runToolCalls(toolCallRequests, this.tools)
      const resultMessage = toolResultsToMessage(toolResults)

      this.messages = [...this.messages, resultMessage]
      callbacks.onMessage?.(resultMessage)
      yield resultMessage

      // Loop — Claude will read the results and respond again
    }
  }

  // Access the full conversation history
  getMessages(): readonly Message[] {
    return this.messages
  }

  // Reset for a new conversation
  reset(): void {
    this.messages = []
  }
}
```

The Claude Code `QueryEngine` in `src/QueryEngine.ts` follows the same structure — a class with a `submitMessage` async generator, mutable message history, and a loop that runs until there are no more tool calls.

---

## 9.9 Passing Tools to the API

The `streamClaude` function needs to accept a `tools` parameter and pass it to the API. Update `src/api.ts`:

```typescript
// src/api.ts — updated CallOptions

export interface CallOptions {
  model?:     string
  maxTokens?: number
  system?:    string
  signal?:    AbortSignal
  tools?:     Array<{              // JSON schema format, not Tool objects
    name:         string
    description:  string
    input_schema: Record<string, unknown>
  }>
}

// Inside streamClaude(), update the messages.create() call:
const stream = await withRetry(
  () => getClient().messages.create(
    {
      model,
      max_tokens: maxTokens,
      messages:   messages as any,
      stream:     true,
      ...(options.system  && { system: options.system }),
      ...(options.tools?.length && { tools: options.tools as any }),
    },
    { signal: options.signal }
  ),
  options.signal,
)
```

---

## 9.10 Wiring It Into the App

Update `src/components/App.tsx` to use the `QueryEngine` instead of calling `runQuery` directly:

```typescript
// src/components/App.tsx — updated

import { QueryEngine } from "../QueryEngine.js"

function App({ model }: { model: string }) {
  const engineRef = useRef(new QueryEngine({ model }))
  // ... rest unchanged — callbacks.onToken still drives setCurrentText
}
```

And in the CLI handler:

```typescript
// src/cli.ts — updated action handler

const engine = new QueryEngine({ model: options.model ?? "claude-opus-4-6" })

for await (const msg of engine.submit(finalPrompt, {
  onToken: token => process.stdout.write(token),
  onCost:  cost  => { /* accumulate */ },
})) {
  // each message is available here if needed
}
```

Test with a question that forces a tool call. First add EchoTool to the system prompt so Claude knows it exists:

```bash
bun run src/cli.ts --print "Use the Echo tool to say hello"
```

You should see the tool call in the stream, followed by Claude's response that incorporates the echo result.

---

## Chapter Summary

| Concept | What it does |
|---|---|
| `Tool<TInput>` generic | `TInput` carries the exact Zod schema type — `z.infer<TInput>` resolves call param types |
| Generic constraint | `TInput extends ZodTypeAny` — restricts the generic to valid Zod schemas |
| `z.infer<T>` | Extracts the TypeScript type from a Zod schema — no manual annotation needed |
| `zodToJsonSchema` | Converts Zod schema to JSON Schema format for the API — cached with `WeakMap` |
| `WeakMap` cache | Keys garbage-collected automatically — safe for caching against object references |
| `tool_use` block | Model's request to call a tool — carries `id`, `name`, `input` |
| `tool_result` block | Your response to a tool call — carries `tool_use_id`, `content`, `is_error` |
| `safeParse` | Validates without throwing — returns `{ success, data }` or `{ success, error }` |
| Partition + `isConcurrencySafe` | Groups consecutive safe tools into concurrent batches, isolates destructive ones |
| `Promise.all` | Runs an array of promises concurrently — resolves when all complete |
| `QueryEngine` | Owns conversation history and the agentic loop — `submit()` is an async generator |
| `is_error: true` | Tells the model the tool failed — it can adjust and retry rather than hallucinating a result |

Next chapter we build `ReadFileTool` — the first tool that does real work, reading any file from the filesystem and returning its contents to Claude.
