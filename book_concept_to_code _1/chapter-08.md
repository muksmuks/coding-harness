# Chapter 8 — Streaming Responses Token by Token

> **What you will build in this chapter:**
> Replace the blocking `callClaude()` from Chapter 7 with a streaming version
> that yields tokens as they arrive. Update the UI to render them in real time.
>
> **TypeScript concepts introduced:** `async function*`, `AsyncGenerator<T, R>`,
> `yield*`, `for await...of`, `AsyncIterable<T>`
>
> **End of chapter:** responses print word by word to the terminal as Claude
> generates them, with tool calls assembled from streamed fragments.

---

## 8.1 Why Streaming Changes Everything

The blocking call from Chapter 7 waits until Claude has finished generating the entire response before returning anything. For a one-sentence answer that might be fine. For a response that takes fifteen seconds to generate — a code review, a refactor, a long explanation — the user stares at a spinner the whole time and has no idea if anything is happening.

Streaming fixes this. Claude sends tokens the moment they are generated. The first word appears on screen within a fraction of a second. The user reads while Claude writes. Cancellation becomes meaningful — if the response goes in the wrong direction, you can interrupt it immediately rather than waiting for the whole thing.

This chapter builds the streaming layer and the async generator type system that carries events from the API all the way to the terminal.

---

## 8.2 Async Generators

A regular function returns once. An `async function*` — an **async generator** — can return many times using `yield`, and each yield can wait for an async operation. Callers consume the values with `for await...of`.

```typescript
// A regular async function — one return value
async function fetchOnce(): Promise<string> {
  return "hello"
}

// An async generator — many yielded values over time
async function* fetchMany(): AsyncGenerator<string> {
  yield "hel"
  await delay(50)
  yield "lo"
  await delay(50)
  yield " world"
}

// Consuming it
for await (const chunk of fetchMany()) {
  process.stdout.write(chunk)  // prints: hello world
}
```

The `AsyncGenerator<T, R>` type has two type parameters: `T` is the type of yielded values, and `R` is the type of the final return value (often `void`). You will see this written as `AsyncGenerator<Token, void>` throughout this chapter.

`yield*` delegates to another generator — it yields every value from the inner generator before continuing:

```typescript
async function* outer(): AsyncGenerator<string> {
  yield "start"
  yield* inner()    // yields everything inner() produces
  yield "end"
}

async function* inner(): AsyncGenerator<string> {
  yield "middle-1"
  yield "middle-2"
}

// Consuming outer() produces: "start", "middle-1", "middle-2", "end"
```

The Claude Code source uses `yield*` extensively to pipe events through layers — the API layer yields raw events, the query layer yields transformed messages, the engine layer yields SDK-ready output. Each layer adds meaning without breaking the stream.

---

## 8.3 What the Streaming API Sends

The Anthropic streaming API uses **Server-Sent Events** (SSE) — a sequence of typed event objects delivered over a single HTTP connection. Each event has a `type` field. Together they describe the lifecycle of one message:

```
message_start          → the response has begun, here is the message ID and initial usage
content_block_start    → a new content block is starting (text, tool_use, or thinking)
content_block_delta    → a fragment of the current content block
content_block_delta    → another fragment
content_block_stop     → the current content block is complete
message_delta          → final usage stats and stop_reason
message_stop           → the message is fully complete
```

A response with plain text looks like this in event form:

```
{ type: "message_start",      message: { id: "msg_01", usage: { input_tokens: 12 } } }
{ type: "content_block_start", index: 0, content_block: { type: "text", text: "" } }
{ type: "content_block_delta", index: 0, delta: { type: "text_delta", text: "Recursion" } }
{ type: "content_block_delta", index: 0, delta: { type: "text_delta", text: " is" } }
{ type: "content_block_delta", index: 0, delta: { type: "text_delta", text: " when" } }
{ type: "content_block_stop",  index: 0 }
{ type: "message_delta",       delta: { stop_reason: "end_turn" }, usage: { output_tokens: 38 } }
{ type: "message_stop" }
```

The SDK handles the raw HTTP parsing — you just consume these events with `for await...of` on the stream object.

---

## 8.4 The Stream Event Types

Before writing code, define the event types our streaming layer will yield. These sit between the raw SDK events and the UI:

```typescript
// src/types.ts — add to existing types

// Raw SDK event — wraps whatever the API sends
export interface StreamEvent {
  type: "stream_event"
  event: {
    type: "message_start" | "content_block_start" | "content_block_delta"
        | "content_block_stop" | "message_delta" | "message_stop"
    [key: string]: unknown
  }
}

// Signals to the UI that a request to the API has started
export interface RequestStartEvent {
  type: "stream_request_start"
}

// Signals to the UI that the API request has finished
export interface RequestEndEvent {
  type:    "stream_request_end"
  usage:   Usage
  model:   string
  costUSD: number
}

// A fully assembled text token ready to display
export interface TextTokenEvent {
  type:  "text_token"
  token: string
}

// A tool call that the model wants to make
export interface ToolCallEvent {
  type:  "tool_call"
  id:    string
  name:  string
  input: unknown
}

export type StreamOutput =
  | RequestStartEvent
  | RequestEndEvent
  | TextTokenEvent
  | ToolCallEvent
  | StreamEvent
```

These are all discriminated unions — the `type` field is the discriminant. The UI can switch on `event.type` and handle each case exactly.

---

## 8.5 Making the Streaming Call

The SDK's streaming API takes `{ stream: true }` in the params and returns an async iterable. The `.withResponse()` chain captures the HTTP response metadata (request ID, headers) alongside the stream:

```typescript
// src/api.ts — updated to support streaming

import type { RawMessageStreamEvent } from "@anthropic-ai/sdk/resources/messages.js"

export async function* streamClaude(
  messages: Message[],
  options:  CallOptions = {},
): AsyncGenerator<StreamOutput, void> {
  const model     = resolveModel(options.model ?? null)
  const maxTokens = options.maxTokens ?? getDefaultMaxTokens(model)
  const started   = Date.now()

  yield { type: "stream_request_start" }

  // Accumulate tool input JSON fragments — parsed after stream ends
  const toolInputBuffers = new Map<number, string>()

  // Accumulate the full response for usage stats at the end
  let inputTokens  = 0
  let outputTokens = 0

  try {
    const stream = await withRetry(
      () => getClient().messages.create(
        {
          model,
          max_tokens: maxTokens,
          messages:   messages as any,
          stream:     true,
          ...(options.system && { system: options.system }),
        },
        { signal: options.signal }
      ),
      options.signal,
    )

    // Consume the SSE stream event by event
    for await (const event of stream) {
      // Yield the raw event so callers that need it can use it
      yield { type: "stream_event", event: event as any }

      switch (event.type) {
        case "message_start":
          inputTokens = event.message.usage.input_tokens
          break

        case "content_block_start":
          if (event.content_block.type === "tool_use") {
            // Initialise an accumulation buffer for this tool call
            toolInputBuffers.set(event.index, "")
          }
          break

        case "content_block_delta":
          if (event.delta.type === "text_delta") {
            // Text token — yield immediately so the UI can display it
            yield { type: "text_token", token: event.delta.text }

          } else if (event.delta.type === "input_json_delta") {
            // Tool input fragment — accumulate, do not yield yet
            const buf = toolInputBuffers.get(event.index) ?? ""
            toolInputBuffers.set(event.index, buf + event.delta.partial_json)
          }
          break

        case "content_block_stop": {
          // If this was a tool call block, parse the accumulated JSON
          const buf = toolInputBuffers.get(event.index)
          if (buf !== undefined) {
            toolInputBuffers.delete(event.index)
            // We need the tool name — find it from the content_block_start
            // In real code this is tracked alongside the buffer.
            // Simplified here for clarity:
            yield {
              type:  "tool_call",
              id:    `tool_${event.index}`,
              name:  "unknown",   // tracked from content_block_start in full impl
              input: safeParseJSON(buf),
            }
          }
          break
        }

        case "message_delta":
          outputTokens = event.usage.output_tokens
          break
      }
    }

  } catch (raw: unknown) {
    const err = classifyError(raw)
    if (err.kind !== "aborted") throw raw
    // If aborted — fall through to yield RequestEndEvent with whatever we have
  }

  const usage: Usage = { input_tokens: inputTokens, output_tokens: outputTokens }

  yield {
    type:    "stream_request_end",
    usage,
    model,
    costUSD: calculateCost(usage, model),
  }
}

function safeParseJSON(raw: string): unknown {
  try   { return JSON.parse(raw) }
  catch { return raw }            // return the raw string if it is invalid JSON
}
```

The Claude Code source does the same accumulation in `src/services/api/claude.ts`. The key detail from lines 2087-2111:

```typescript
// src/services/api/claude.ts (from the real source)

case "input_json_delta":
  contentBlock.input += delta.partial_json  // accumulate JSON string

// After stream ends:
if (typeof contentBlock.input === "string") {
  const parsed = safeParseJSON(contentBlock.input)
  // use parsed input for tool execution
}
```

Tool input arrives in JSON fragments because the model generates it token by token, exactly like text. The fragments are meaningless until the stream ends and you join them.

---

## 8.6 Consuming the Stream in the Query Loop

With the streaming generator in place, the query loop from Chapter 1's preview can now be written properly. It consumes `StreamOutput` events and routes each one:

```typescript
// src/query.ts

import type { Message, StreamOutput, TextTokenEvent, ToolCallEvent } from "./types.js"
import { streamClaude } from "./api.js"

export interface QueryCallbacks {
  onToken:   (token: string) => void
  onCost:    (costUSD: number, usage: Usage) => void
}

export async function* runQuery(
  messages: Message[],
  options:  CallOptions,
  cb:       QueryCallbacks,
): AsyncGenerator<Message, void> {

  while (true) {
    const textParts:  string[]     = []
    const toolCalls:  ToolCallEvent[] = []
    let   stopReason: string | null   = null

    // Consume one full turn of streaming output
    for await (const event of streamClaude(messages, options)) {
      switch (event.type) {
        case "stream_request_start":
          break   // UI can show a spinner here

        case "text_token":
          textParts.push(event.token)
          cb.onToken(event.token)     // send to UI in real time
          break

        case "tool_call":
          toolCalls.push(event)
          break

        case "stream_request_end":
          cb.onCost(event.costUSD, event.usage)
          break

        case "stream_event":
          if (event.event.type === "message_delta") {
            stopReason = (event.event as any).delta?.stop_reason ?? null
          }
          break
      }
    }

    // Assemble the assistant message from what we collected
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

    messages = [...messages, assistantMessage]
    yield assistantMessage

    // If no tool calls, the loop is done
    if (toolCalls.length === 0 || stopReason === "end_turn") {
      return
    }

    // Otherwise, run the tools and continue — built in Chapter 9
    const toolResults = await runTools(toolCalls, options)
    const toolResultMessage: Message = {
      role:    "user",
      content: toolResults,
    }
    messages = [...messages, toolResultMessage]
    yield toolResultMessage
  }
}
```

The `while(true)` loop is the agentic loop from the architecture sketch in Chapter 1. Each iteration sends messages, receives a response, and — if the response contains tool calls — runs them and loops again. `return` exits the generator when there are no more tool calls.

---

## 8.7 Streaming into the UI

The `ResponseArea` component from Chapter 4 receives an `AsyncIterable<string>` and appends each token. Now we can wire it to the real streaming generator. The key change is that instead of passing a stream directly to the component as a prop, the parent component manages the stream and pushes tokens into state:

```typescript
// src/components/App.tsx — updated for real streaming

import React, { useState, useRef, useCallback } from "react"
import { Box, Text, useInput, render }            from "ink"
import { Spinner }                                from "./components/Spinner.js"
import { InputBox }                               from "./components/InputBox.js"
import { runQuery }                               from "./query.js"
import type { Message, Usage }                    from "./types.js"

function App({ model }: { model: string }) {
  const [messages,    setMessages]    = useState<Message[]>([])
  const [streaming,   setStreaming]   = useState(false)
  const [currentText, setCurrentText] = useState("")
  const [totalCost,   setTotalCost]   = useState(0)
  const controllerRef                 = useRef<AbortController | null>(null)

  useInput((input, key) => {
    if (key.ctrl && input === "c") {
      if (controllerRef.current) {
        controllerRef.current.abort()
        controllerRef.current = null
      } else {
        process.exit(0)
      }
    }
  })

  const handleSubmit = useCallback(async (prompt: string) => {
    if (!prompt.trim() || streaming) return

    const userMessage: Message = { role: "user", content: prompt }
    const history = [...messages, userMessage]

    setMessages(history)
    setStreaming(true)
    setCurrentText("")

    const controller = new AbortController()
    controllerRef.current = controller

    try {
      for await (const msg of runQuery(
        history,
        { model, signal: controller.signal },
        {
          onToken: token => setCurrentText(prev => prev + token),
          onCost:  (cost, usage) => setTotalCost(prev => prev + cost),
        },
      )) {
        setMessages(prev => [...prev, msg])
        setCurrentText("")
      }
    } catch (error) {
      if (error instanceof Error && error.name !== "AbortError") {
        setCurrentText(`\n[Error: ${error.message}]`)
      }
    } finally {
      controllerRef.current = null
      setStreaming(false)
    }
  }, [messages, model, streaming])

  // Render previous completed messages
  const completedMessages = messages.filter(m => m.role === "assistant")

  return (
    <Box flexDirection="column" height="100%">
      <Box flex={1} flexDirection="column" paddingLeft={1} paddingTop={1}>
        {completedMessages.map((msg, i) => (
          <Box key={i} flexDirection="column" marginBottom={1}>
            {Array.isArray(msg.content)
              ? msg.content
                  .filter(b => b.type === "text")
                  .map((b, j) => <Text key={j}>{(b as any).text}</Text>)
              : <Text>{msg.content as string}</Text>}
          </Box>
        ))}

        {/* Currently streaming text */}
        {(streaming || currentText) && (
          <Box flexDirection="column" gap={1}>
            <Spinner label="Thinking..." active={streaming && !currentText} />
            {currentText && <Text>{currentText}</Text>}
          </Box>
        )}
      </Box>

      {!streaming && (
        <Box paddingLeft={1} paddingBottom={1}>
          <InputBox onSubmit={handleSubmit} />
        </Box>
      )}

      {/* Status line */}
      <Box
        flexDirection="row"
        paddingLeft={1}
        paddingRight={1}
        borderStyle="single"
        borderTop
        borderBottom={false}
        borderLeft={false}
        borderRight={false}
      >
        <Text dimColor>{model}</Text>
        <Box flex={1} />
        <Text dimColor>${totalCost.toFixed(4)}</Text>
      </Box>
    </Box>
  )
}
```

---

## 8.8 The Idle Watchdog

Long-running requests can hang silently — the connection stays open but no events arrive. The Claude Code source handles this with a watchdog timer in `src/services/api/claude.ts`. Each event resets the timer. If no event arrives for 90 seconds, the stream is forcibly aborted:

```typescript
// Pattern from src/services/api/claude.ts (lines 1877-1929)

const IDLE_TIMEOUT_MS = 90_000   // 90 seconds

async function* streamWithWatchdog<T>(
  source: AsyncIterable<T>,
  signal: AbortSignal,
): AsyncGenerator<T> {
  let timer: ReturnType<typeof setTimeout> | null = null

  const resetTimer = () => {
    if (timer) clearTimeout(timer)
    timer = setTimeout(() => {
      // No events for 90s — abort
      abort.abort(new Error("Stream idle timeout"))
    }, IDLE_TIMEOUT_MS)
  }

  const abort = new AbortController()

  // If the caller aborts, we abort too
  signal.addEventListener("abort", () => abort.abort(signal.reason))

  try {
    resetTimer()
    for await (const event of source) {
      resetTimer()
      yield event
    }
  } finally {
    if (timer) clearTimeout(timer)
  }
}
```

Add this wrapper inside `streamClaude()` around the `for await` loop for production robustness.

---

## 8.9 Testing the Stream

Run the interactive UI and try a question that produces a long response:

```bash
bun run src/cli.ts
```

Type a question and press Enter. You should see tokens appear one by one as Claude generates them. The cost counter in the status line updates when the stream ends.

Test cancellation: ask a long question, then press Ctrl+C while the response is streaming. The stream stops immediately and the input box reappears. No restart needed.

Test `--print` mode with streaming — it still works because `runQuery` is consumed in the CLI handler the same way:

```bash
bun run src/cli.ts --print "Write a 200 word explanation of async generators"
```

The output prints incrementally to stdout.

---

## Chapter Summary

| Concept | What it does |
|---|---|
| `async function*` | A function that yields multiple values asynchronously over time |
| `AsyncGenerator<T, R>` | The return type — `T` is yielded type, `R` is final return type |
| `yield` | Produces one value to the caller and pauses until the next `next()` call |
| `yield*` | Delegates to another generator — yields all its values inline |
| `for await...of` | Consumes an async generator or async iterable one value at a time |
| `AsyncIterable<T>` | Any object with `[Symbol.asyncIterator]()` — the minimal streaming interface |
| SSE event sequence | `message_start` → `content_block_*` → `message_delta` → `message_stop` |
| `text_delta` | Each event carries a small string fragment — concatenate to build the full text |
| `input_json_delta` | Tool input arrives as JSON fragments — accumulate as string, parse at the end |
| `RequestStartEvent` | Bookend event yielded before the API call — tells the UI to show a spinner |
| `RequestEndEvent` | Bookend event yielded after — carries final usage and cost |
| Idle watchdog | Timer reset on each event — aborts after 90s of silence |
| `withRetry<T>` with streams | Wrap the stream creation call, not the stream consumption |

Next chapter we wire tool execution into the query loop — when Claude requests a tool call, we run it and feed the result back so it can continue reasoning.
