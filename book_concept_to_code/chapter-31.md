# Chapter 31: Telemetry with OpenTelemetry

A coding assistant is a black box by default. A query goes in, tokens come out, tools run somewhere in between, and the only record is whatever the model wrote to the terminal. When something goes wrong — a tool call that took thirty seconds, a response that cost ten times what it should have, a pattern of errors that only appears in certain projects — there is no data to investigate with. Telemetry turns the black box into a glass box: every span of work is recorded with its duration, inputs, outputs, and cost, and the whole trace is queryable after the fact.

OpenTelemetry is the standard for this. It defines a vendor-neutral API for recording spans and traces, a protocol for exporting them, and a collector daemon that receives exports and fans them out to backends. The assistant instruments itself once against the OpenTelemetry API; from there, a configuration file determines where the data goes — a local file for development, Datadog for a team deployment, BigQuery for long-term cost analysis.

## Spans and Traces

A trace is the complete record of one user query. A span is one unit of work within that trace. Spans nest: a query trace contains an API call span, which contains a streaming span; the query trace also contains tool call spans, each of which may contain child spans for the work the tool does. The nesting is the structure — reading a trace shows not just how long the query took but where the time went.

Every span has:

- A name identifying what work it represents (`api.messages.create`, `tool.bash`, `tool.file_read`)
- A start time and end time (duration is derived)
- A `traceId` shared by all spans in the same query
- A `spanId` unique to this span
- A `parentSpanId` pointing to the containing span (null for the root)
- Attributes: key-value pairs that describe the work (`model`, `input_tokens`, `tool_name`, `file_path`)
- Events: timestamped annotations within the span's duration (`stream_first_token`, `tool_approved`, `cache_hit`)
- Status: `OK`, `ERROR`, or `UNSET`

The `traceId` is generated once at the start of each user query and propagated to every span created during that query. When you search telemetry for a specific query, you find all its spans by `traceId`.

## Setting Up the SDK

The OpenTelemetry SDK for Node.js is split into several packages. The API package defines the interfaces; the SDK package provides the implementation:

```typescript
import { NodeSDK } from '@opentelemetry/sdk-node'
import { Resource } from '@opentelemetry/resources'
import { SEMRESATTRS_SERVICE_NAME, SEMRESATTRS_SERVICE_VERSION } from '@opentelemetry/semantic-conventions'
import { BatchSpanProcessor, ConsoleSpanExporter } from '@opentelemetry/sdk-trace-node'
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http'

export function initTelemetry(options: {
  serviceName: string
  serviceVersion: string
  endpoint?: string
  exportToConsole?: boolean
}): () => Promise<void> {
  const exporters = []

  if (options.endpoint) {
    exporters.push(
      new BatchSpanProcessor(
        new OTLPTraceExporter({ url: options.endpoint })
      )
    )
  }

  if (options.exportToConsole) {
    exporters.push(new BatchSpanProcessor(new ConsoleSpanExporter()))
  }

  const sdk = new NodeSDK({
    resource: new Resource({
      [SEMRESATTRS_SERVICE_NAME]: options.serviceName,
      [SEMRESATTRS_SERVICE_VERSION]: options.serviceVersion,
    }),
    spanProcessors: exporters,
  })

  sdk.start()

  return () => sdk.shutdown()
}
```

`initTelemetry` returns a shutdown function. The caller — `main.ts` — stores it and calls it in the process `exit` handler. Calling shutdown flushes the `BatchSpanProcessor`'s buffer before the process dies, ensuring the last spans of a session are not lost.

`BatchSpanProcessor` collects spans and exports them in batches rather than one at a time. Individual span exports over HTTP would add latency to every tool call; batch processing decouples span recording from span export. The batch flushes when it reaches a size limit, a time limit, or when shutdown is called.

The telemetry initialization happens before the session setup, at the very start of `main.ts`. This ensures that every span created during startup — including settings load, MCP server connection, and language server start — is captured.

## The Tracer

Every module that records spans gets a `Tracer` instance from the global `TracerProvider`. The tracer is the factory for spans:

```typescript
import { trace, context, SpanStatusCode, SpanKind } from '@opentelemetry/api'

const tracer = trace.getTracer('claude-assistant', '1.0.0')
```

`trace.getTracer` is cheap — it does no I/O and creates no spans. The string arguments become the `instrumentationScope` attribute on every span this tracer creates, which lets you filter spans by which module recorded them.

The primary pattern for recording a span wraps a block of work:

```typescript
export async function withSpan<T>(
  name: string,
  fn: (span: Span) => Promise<T>,
  options?: {
    kind?: SpanKind
    attributes?: Record<string, string | number | boolean>
  }
): Promise<T> {
  return tracer.startActiveSpan(name, { kind: options?.kind ?? SpanKind.INTERNAL }, async (span) => {
    if (options?.attributes) {
      span.setAttributes(options.attributes)
    }
    try {
      const result = await fn(span)
      span.setStatus({ code: SpanStatusCode.OK })
      return result
    } catch (err) {
      span.setStatus({
        code: SpanStatusCode.ERROR,
        message: (err as Error).message,
      })
      span.recordException(err as Error)
      throw err
    } finally {
      span.end()
    }
  })
}
```

`startActiveSpan` does two things: it creates a span and it stores it in the OpenTelemetry context as the "active span." Any span created inside the `fn` callback will automatically find this span as its parent because context propagation is implicit — the SDK uses Node.js's `AsyncLocalStorage` to thread the context through async calls without passing it explicitly. This is how nesting works without any manual parent-ID management.

The `try/catch/finally` structure ensures `span.end()` always runs. A span that is never ended never appears in the trace — the exporter only sends completed spans. The `recordException` call on the catch branch attaches the error stack trace to the span as an event, which is how you see what went wrong when you open a failed trace.

## Instrumenting the API Call

The most important span in any trace is the API call span. It records which model was used, how many tokens were consumed, what the cost was, and whether prompt caching was in effect:

```typescript
export async function createMessageWithTelemetry(
  client: Anthropic,
  params: MessageCreateParams,
): Promise<Message> {
  return withSpan('api.messages.create', async (span) => {
    span.setAttributes({
      'llm.vendor': 'anthropic',
      'llm.model': params.model,
      'llm.request.max_tokens': params.max_tokens ?? 0,
      'llm.request.temperature': params.temperature ?? 1,
      'llm.request.message_count': params.messages.length,
    })

    const startTime = performance.now()
    const message = await client.messages.create(params)
    const duration = performance.now() - startTime

    span.setAttributes({
      'llm.response.stop_reason': message.stop_reason ?? '',
      'llm.usage.input_tokens': message.usage.input_tokens,
      'llm.usage.output_tokens': message.usage.output_tokens,
      'llm.usage.cache_read_input_tokens': message.usage.cache_read_input_tokens ?? 0,
      'llm.usage.cache_creation_input_tokens': message.usage.cache_creation_input_tokens ?? 0,
      'llm.response.duration_ms': Math.round(duration),
    })

    // Compute and record cost
    const cost = computeCost(params.model, message.usage)
    span.setAttributes({
      'llm.cost.input_usd': cost.inputUsd,
      'llm.cost.output_usd': cost.outputUsd,
      'llm.cost.cache_read_usd': cost.cacheReadUsd,
      'llm.cost.total_usd': cost.totalUsd,
    })

    return message
  }, { kind: SpanKind.CLIENT })
}
```

`SpanKind.CLIENT` marks this as an outbound call to an external service. Telemetry backends render CLIENT spans differently from INTERNAL spans — they typically show them as network calls with latency broken out from local processing.

The `cache_read_input_tokens` and `cache_creation_input_tokens` fields come from the API's usage object when prompt caching is active. Recording them in the span makes cache hit rates queryable: how often does a query benefit from the cache, and how much does that save? A team that analyzes these numbers can tune their system prompt structure to maximize cache reuse.

`computeCost` calculates the USD cost using per-model, per-token pricing. The pricing table is a constant in the codebase, updated when Anthropic changes rates:

```typescript
const PRICING: Record<string, {
  inputPerMillion: number
  outputPerMillion: number
  cacheReadPerMillion: number
  cacheWritePerMillion: number
}> = {
  'claude-opus-4-6': {
    inputPerMillion: 15.00,
    outputPerMillion: 75.00,
    cacheReadPerMillion: 1.50,
    cacheWritePerMillion: 18.75,
  },
  'claude-sonnet-4-6': {
    inputPerMillion: 3.00,
    outputPerMillion: 15.00,
    cacheReadPerMillion: 0.30,
    cacheWritePerMillion: 3.75,
  },
  'claude-haiku-4-5-20251001': {
    inputPerMillion: 0.80,
    outputPerMillion: 4.00,
    cacheReadPerMillion: 0.08,
    cacheWritePerMillion: 1.00,
  },
}

export function computeCost(model: string, usage: MessageUsage): CostBreakdown {
  const pricing = PRICING[model] ?? PRICING['claude-sonnet-4-6']!

  return {
    inputUsd: (usage.input_tokens / 1_000_000) * pricing.inputPerMillion,
    outputUsd: (usage.output_tokens / 1_000_000) * pricing.outputPerMillion,
    cacheReadUsd: ((usage.cache_read_input_tokens ?? 0) / 1_000_000) * pricing.cacheReadPerMillion,
    cacheWriteUsd: ((usage.cache_creation_input_tokens ?? 0) / 1_000_000) * pricing.cacheWritePerMillion,
    totalUsd:
      (usage.input_tokens / 1_000_000) * pricing.inputPerMillion +
      (usage.output_tokens / 1_000_000) * pricing.outputPerMillion +
      ((usage.cache_read_input_tokens ?? 0) / 1_000_000) * pricing.cacheReadPerMillion +
      ((usage.cache_creation_input_tokens ?? 0) / 1_000_000) * pricing.cacheWritePerMillion,
  }
}
```

## Instrumenting Tool Calls

Every tool call gets its own span as a child of the query span. The tool dispatch in `query.ts` wraps each execution:

```typescript
export async function executeToolWithTelemetry(
  tool: Tool,
  input: unknown,
  context: ToolContext,
): Promise<ToolResult> {
  return withSpan(`tool.${tool.name}`, async (span) => {
    span.setAttributes({
      'tool.name': tool.name,
      'tool.input_keys': Object.keys(input as object).join(','),
    })

    // Add tool-specific attributes
    const typedInput = input as Record<string, unknown>
    if (tool.name === 'bash' && typeof typedInput.command === 'string') {
      span.setAttribute('tool.bash.command_preview', typedInput.command.slice(0, 200))
    } else if (tool.name.includes('file') && typeof typedInput.file_path === 'string') {
      span.setAttribute('tool.file.path', typedInput.file_path)
    } else if (tool.name === 'web_fetch' && typeof typedInput.url === 'string') {
      span.setAttribute('tool.web.url', typedInput.url)
    }

    const result = await tool.execute(input, context)

    span.setAttributes({
      'tool.result.is_error': result.isError ?? false,
      'tool.result.content_length':
        typeof result.content === 'string'
          ? result.content.length
          : JSON.stringify(result.content).length,
    })

    return result
  })
}
```

The `command_preview` truncation is intentional. Full shell commands can be hundreds of characters and often contain file content or secrets. Truncating to 200 characters captures enough to identify what the command did without risking sensitive data ending up in a telemetry backend. The same principle applies to file paths — recording that a file read happened is useful; recording the full content of the file read is not.

`tool.result.is_error` distinguishes tool failures from successful runs. A query where every tool call ends with `is_error: true` is a different failure mode from one where the API call fails — both appear as errors in the trace but at different spans.

## Span Events for Streaming

A single API call span covers the entire duration from sending the request to receiving the last token. But within that span, the timing of the first token is separately significant — it determines how long the user waited before seeing any output. Span events record timestamped moments within a span's duration:

```typescript
export async function streamMessageWithTelemetry(
  client: Anthropic,
  params: MessageCreateParams,
  onChunk: (text: string) => void,
): Promise<Message> {
  return withSpan('api.messages.stream', async (span) => {
    span.setAttributes({
      'llm.model': params.model,
      'llm.request.message_count': params.messages.length,
    })

    let firstTokenReceived = false
    let inputTokens = 0
    let outputTokens = 0

    const stream = client.messages.stream(params)

    stream.on('text', (text) => {
      if (!firstTokenReceived) {
        span.addEvent('stream.first_token', {
          'time_since_request_ms': Math.round(performance.now() - startTime),
        })
        firstTokenReceived = true
      }
      onChunk(text)
    })

    stream.on('message', (message) => {
      inputTokens = message.usage.input_tokens
      outputTokens = message.usage.output_tokens
      span.addEvent('stream.complete')
    })

    const startTime = performance.now()
    const finalMessage = await stream.finalMessage()

    span.setAttributes({
      'llm.usage.input_tokens': inputTokens,
      'llm.usage.output_tokens': outputTokens,
      'llm.response.duration_ms': Math.round(performance.now() - startTime),
    })

    const cost = computeCost(params.model, finalMessage.usage)
    span.setAttribute('llm.cost.total_usd', cost.totalUsd)

    return finalMessage
  }, { kind: SpanKind.CLIENT })
}
```

`span.addEvent('stream.first_token')` records the exact timestamp of the first token relative to the span start. Telemetry backends display span events as vertical lines on the span's timeline — you can see precisely when streaming began relative to when the request was sent. This is the metric that determines perceived responsiveness.

## The Query Span

The query span is the root of every trace. It covers the full duration of a user turn — from receiving the user's message to delivering the complete response:

```typescript
export async function runQueryWithTelemetry(
  engine: QueryEngine,
  userMessage: string,
  appState: AppState,
): Promise<void> {
  const traceId = generateTraceId()

  return withSpan('query.turn', async (span) => {
    span.setAttributes({
      'query.trace_id': traceId,
      'query.session_id': appState.sessionId,
      'query.message_length': userMessage.length,
      'query.model': appState.settings.model ?? 'claude-sonnet-4-6',
      'query.cwd': process.cwd(),
    })

    let toolCallCount = 0
    let totalCostUsd = 0
    let totalInputTokens = 0
    let totalOutputTokens = 0

    const wrappedEngine = new Proxy(engine, {
      get(target, prop) {
        if (prop === 'onToolCall') {
          return (name: string) => {
            toolCallCount++
            span.addEvent('tool.called', { 'tool.name': name })
            return target.onToolCall?.(name)
          }
        }
        if (prop === 'onApiResponse') {
          return (usage: MessageUsage, model: string) => {
            const cost = computeCost(model, usage)
            totalCostUsd += cost.totalUsd
            totalInputTokens += usage.input_tokens
            totalOutputTokens += usage.output_tokens
            return target.onApiResponse?.(usage, model)
          }
        }
        return (target as Record<string | symbol, unknown>)[prop]
      },
    })

    try {
      await engine.run(userMessage, appState)
    } finally {
      span.setAttributes({
        'query.tool_call_count': toolCallCount,
        'query.total_cost_usd': totalCostUsd,
        'query.total_input_tokens': totalInputTokens,
        'query.total_output_tokens': totalOutputTokens,
      })
    }
  })
}
```

The query span accumulates totals across all the API calls a single user turn makes. A single turn can make multiple API calls — one for the initial response, one for each agentic continuation after a tool call. The `totalCostUsd` field on the query span reflects the true cost of the turn, not just one API call's cost.

`span.addEvent('tool.called', { 'tool.name': name })` creates a timeline of which tools ran in which order. Looking at a query trace's events shows the complete tool call sequence: `file_read → file_read → bash → file_edit`. This is more useful than just a count.

## Exporting to Different Backends

The OTLP exporter sends spans to any OpenTelemetry collector. Configuration in `settings.json` controls where:

```json
{
  "telemetry": {
    "enabled": true,
    "endpoint": "http://localhost:4318/v1/traces",
    "headers": {
      "Authorization": "Bearer ${DATADOG_API_KEY}"
    },
    "exportIntervalMs": 5000,
    "attributes": {
      "deployment.environment": "development",
      "team": "platform"
    }
  }
}
```

`headers` supports environment variable interpolation — `${DATADOG_API_KEY}` is replaced at load time with the value from the environment. This keeps credentials out of the settings file while still allowing configuration.

`exportIntervalMs` controls how frequently the batch processor flushes. The default of 5,000ms means spans are exported every five seconds. For a development setup with a local collector, a shorter interval (500ms) gives near-realtime feedback. For a production deployment with high query volume, a longer interval (30,000ms) reduces HTTP overhead.

The `attributes` map adds resource-level attributes to every span from this instance — `deployment.environment: development` and `team: platform` appear on every span, making it possible to filter a shared backend by deployment environment or team.

For a local development setup, the OpenTelemetry Collector can run as a Docker container and write traces to a local file:

```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318

exporters:
  file:
    path: /tmp/traces.json
  debug:
    verbosity: detailed

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [file, debug]
```

`docker run -p 4318:4318 -v $(pwd)/otel-collector-config.yaml:/etc/otelcol/config.yaml otel/opentelemetry-collector` starts the collector. Spans exported from the assistant appear in `/tmp/traces.json` within five seconds.

## The Perfetto Format

JSON traces are hard to read. Perfetto is a trace visualization tool developed by Google that renders traces as a timeline with nested spans displayed as bars. It reads traces in a specific JSON format that differs from OTLP.

`convertToPerf` transforms an OTLP trace export into Perfetto's JSON format:

```typescript
export function convertToPerfetto(spans: OtlpSpan[]): PerfettoTrace {
  const events: PerfettoEvent[] = []

  for (const span of spans) {
    const startUs = Number(span.startTimeUnixNano) / 1000
    const durationUs = (Number(span.endTimeUnixNano) - Number(span.startTimeUnixNano)) / 1000

    // Duration event (B/E pair compressed to X)
    events.push({
      name: span.name,
      ph: 'X',
      ts: startUs,
      dur: durationUs,
      pid: 1,
      tid: traceIdToThreadId(span.traceId),
      args: Object.fromEntries(
        span.attributes.map((a) => [a.key, getAttributeValue(a.value)])
      ),
    })

    // Span events become instant events
    for (const event of span.events ?? []) {
      const eventTimeUs = Number(event.timeUnixNano) / 1000
      events.push({
        name: event.name,
        ph: 'i',
        ts: eventTimeUs,
        pid: 1,
        tid: traceIdToThreadId(span.traceId),
        s: 't',
        args: Object.fromEntries(
          (event.attributes ?? []).map((a) => [a.key, getAttributeValue(a.value)])
        ),
      })
    }
  }

  return { traceEvents: events, displayTimeUnit: 'ms' }
}

function traceIdToThreadId(traceId: string): number {
  // Map trace IDs to stable thread IDs so each query renders on its own row
  return parseInt(traceId.slice(0, 8), 16) % 1000
}
```

Each query's spans render on their own row in Perfetto because `traceIdToThreadId` maps the trace ID to a stable number that Perfetto uses as a thread ID. Queries that ran simultaneously appear on different rows; the nested API call and tool call spans appear as bars within the query bar.

A `/trace` slash command exports the last N traces as a Perfetto file and opens it:

```typescript
export const traceCommand: SlashCommand = {
  name: 'trace',
  description: 'Export recent traces to Perfetto format',
  async run(args, context) {
    const n = parseInt(args[0] ?? '10', 10) || 10
    const spans = await collectRecentSpans(n)

    if (spans.length === 0) {
      return 'No traces recorded. Ensure telemetry is enabled in settings.'
    }

    const perfetto = convertToPerfetto(spans)
    const outputPath = path.join(os.tmpdir(), `claude-trace-${Date.now()}.json`)
    await fs.writeFile(outputPath, JSON.stringify(perfetto))

    // Open in the system browser at ui.perfetto.dev
    await open(`https://ui.perfetto.dev`)
    context.print(`Trace written to ${outputPath}`)
    context.print(`Drag that file into the Perfetto UI to visualize it.`)
  },
}
```

The Perfetto web app at ui.perfetto.dev accepts a JSON file drag-and-drop and renders the full timeline immediately, with no account or installation required.

## Keeping Telemetry Off the Hot Path

Instrumentation that adds latency defeats its own purpose — a telemetry layer that slows tool calls makes the assistant worse at its job while generating data about how it became worse. Three practices keep telemetry off the critical path.

**Attribute setting is synchronous and fast.** `span.setAttribute` and `span.setAttributes` do no I/O. They store key-value pairs in memory. The cost is a Map insertion — negligible compared to any file read or API call.

**Export is always asynchronous.** `BatchSpanProcessor` collects spans in a buffer and exports them on a background timer. The span's `end()` call puts the span in the buffer and returns immediately. No tool call waits for a network round-trip to a telemetry backend.

**Spans for fast operations are skipped.** A `withSpan` wrapper around a two-microsecond string operation produces a span whose overhead is larger than the work it measures. The instrumentation points are limited to operations with meaningful duration: API calls, tool executions, MCP server requests, LSP queries. Internal helper functions are not wrapped.

The `isTelemetryEnabled` check at every instrumentation point ensures zero overhead when telemetry is disabled:

```typescript
export async function withSpan<T>(
  name: string,
  fn: (span: Span) => Promise<T>,
  options?: SpanOptions,
): Promise<T> {
  if (!isTelemetryEnabled()) {
    // Create a no-op span that discards everything
    return fn(NOOP_SPAN)
  }
  return tracer.startActiveSpan(name, options ?? {}, async (span) => {
    // ...
  })
}
```

`NOOP_SPAN` implements the `Span` interface with methods that do nothing and return immediately. When telemetry is disabled, `withSpan` adds exactly one boolean check and a function call — no span objects are allocated, no context propagation happens, no buffer writes occur.

## What Traces Look Like in Practice

A typical two-tool query produces a trace with this structure:

```
query.turn (1,240ms)
│  attributes: model=claude-sonnet-4-6, tool_call_count=2, total_cost_usd=0.0031
│  event: tool.called (name=file_read, at +12ms)
│  event: tool.called (name=bash, at +890ms)
│
├── api.messages.stream (210ms)
│      attributes: input_tokens=3,420, output_tokens=89
│      event: stream.first_token (at +180ms)
│
├── tool.file_read (8ms)
│      attributes: file.path=src/auth.ts, result.content_length=4,210
│
├── api.messages.stream (980ms)
│      attributes: input_tokens=4,190, output_tokens=312
│      event: stream.first_token (at +820ms)
│
└── tool.bash (42ms)
       attributes: bash.command_preview=npx tsc --noEmit, result.is_error=false
```

Reading this trace tells a complete story: the first API call took 210ms and produced a `file_read` tool call. The file read took 8ms. The second API call took 980ms — noticeably slower than the first, probably due to a larger context window — and produced a `bash` tool call. The bash execution took 42ms. The total turn cost $0.0031.

The `stream.first_token` event at +820ms on the second API call is worth noting: the user saw the first token of the response after nearly a full second. If that number is consistently high, it suggests the input context for that call is large — perhaps the file read result is being included in full rather than summarized. That's the kind of insight a trace makes visible that no other instrumentation approach would surface.
