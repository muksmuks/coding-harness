# Chapter 11: Prompt Caching and Cost Control

Every API call you make to Claude sends some amount of shared, static content along with the user's message. Your system prompt is the same every turn. Your tool schemas don't change between requests. If you're reading a large file to provide context, most of it is identical to the previous turn. Without caching, you pay full input-token price for all of that repetition — thousands of tokens, every request, all billed at the same rate as the user's new message.

Prompt caching changes this. You mark the static parts of your request with a `cache_control` annotation. The first time that content passes through the API, it's tokenized and stored server-side with a time-to-live. Subsequent requests that include the same prefix hit the cache and pay a fraction of the regular input rate — ten times cheaper, in the case of Sonnet. You build the cache once, then amortize its cost across every turn until it expires.

By the end of this chapter, your assistant tracks every token consumed and every cent spent, displays a cost summary after each turn, and marks its system prompt and tool schemas for caching so multi-turn conversations get progressively cheaper after the first exchange.

## The Four Token Buckets

The API's `usage` object in every response contains more fields than the basic `input_tokens` / `output_tokens` pair you've been reading so far:

```typescript
// What the API actually returns in usage
{
  input_tokens: number,             // new tokens not in cache
  output_tokens: number,            // generated tokens
  cache_creation_input_tokens: number,  // tokens written to cache (first time)
  cache_read_input_tokens: number,  // tokens read from cache (hits)
}
```

On a cache miss — the first call with a given prefix, or any call after the cache expires — `cache_creation_input_tokens` is nonzero and `cache_read_input_tokens` is zero. The creation tokens cost slightly more than regular input tokens to account for the storage work. On a cache hit, the relationship inverts: `cache_read_input_tokens` is large and `cache_creation_input_tokens` is zero. The read tokens cost about one-tenth of regular input tokens.

The economics work out clearly once you have numbers. For `claude-sonnet-4-6`, regular input tokens cost $3 per million. Cache creation costs $3.75 per million (25% premium). Cache reads cost $0.30 per million (90% discount). If your system prompt is 2,000 tokens and you have 20 turns in a session, without caching you pay 20 × 2,000 = 40,000 input tokens at $3/Mtok = $0.12 just for the system prompt repetition. With caching you pay 2,000 creation tokens at $3.75/Mtok = $0.0075 once, then 19 × 2,000 read tokens at $0.30/Mtok = $0.0114. Total: $0.019 — roughly six times cheaper.

Create `src/cost.ts` to formalize this:

```typescript
// src/cost.ts

export type ModelCosts = {
  inputTokens: number            // USD per million tokens
  outputTokens: number
  cacheWriteTokens: number       // USD per million — first-time cache population
  cacheReadTokens: number        // USD per million — cache hit reads
}

// Sonnet 4.x family: $3 input / $15 output
export const COST_SONNET: ModelCosts = {
  inputTokens: 3,
  outputTokens: 15,
  cacheWriteTokens: 3.75,
  cacheReadTokens: 0.3,
}

// Opus 4.5/4.6: $5 input / $25 output
export const COST_OPUS_4_5: ModelCosts = {
  inputTokens: 5,
  outputTokens: 25,
  cacheWriteTokens: 6.25,
  cacheReadTokens: 0.5,
}

// Haiku 4.5: $1 input / $5 output
export const COST_HAIKU_4_5: ModelCosts = {
  inputTokens: 1,
  outputTokens: 5,
  cacheWriteTokens: 1.25,
  cacheReadTokens: 0.1,
}

const MODEL_COSTS: Record<string, ModelCosts> = {
  'claude-sonnet-4-6': COST_SONNET,
  'claude-sonnet-4-5': COST_SONNET,
  'claude-opus-4-6': COST_OPUS_4_5,
  'claude-opus-4-5': COST_OPUS_4_5,
  'claude-haiku-4-5': COST_HAIKU_4_5,
}

const FALLBACK_COSTS = COST_SONNET
```

The `as const satisfies ModelCosts` pattern from Chapter 3 would work here too — it would prevent accidentally writing `cacheWriteTokens: '3.75'` (a string instead of a number) while still letting TypeScript infer the literal types. For a table you'll update as new models launch, the simple object literal shown above is more readable.

## Calculating Cost From a Usage Object

The calculation maps each bucket to its price and sums:

```typescript
export interface UsageSnapshot {
  inputTokens: number
  outputTokens: number
  cacheWriteTokens: number
  cacheReadTokens: number
}

export function calculateCostUSD(model: string, usage: UsageSnapshot): number {
  const costs = MODEL_COSTS[model] ?? FALLBACK_COSTS
  return (
    (usage.inputTokens / 1_000_000) * costs.inputTokens +
    (usage.outputTokens / 1_000_000) * costs.outputTokens +
    (usage.cacheWriteTokens / 1_000_000) * costs.cacheWriteTokens +
    (usage.cacheReadTokens / 1_000_000) * costs.cacheReadTokens
  )
}
```

Dividing by `1_000_000` converts from "per million" pricing to per-token cost. The numeric separator (`1_000_000`) has no runtime effect — it's purely visual, grouping the digits the same way a human would write it. TypeScript has supported this since 2.7.

## The CostTracker Class

Individual turn costs matter, but what users actually care about is cumulative session cost. A `CostTracker` holds a running total and exposes the per-turn and session-total figures for display:

```typescript
export class CostTracker {
  private sessionTotalUSD = 0
  private sessionUsage: UsageSnapshot = {
    inputTokens: 0,
    outputTokens: 0,
    cacheWriteTokens: 0,
    cacheReadTokens: 0,
  }
  private lastTurnCostUSD = 0
  private lastTurnUsage: UsageSnapshot | null = null

  recordTurn(model: string, rawUsage: {
    input_tokens: number
    output_tokens: number
    cache_creation_input_tokens?: number
    cache_read_input_tokens?: number
  }): void {
    const usage: UsageSnapshot = {
      inputTokens: rawUsage.input_tokens,
      outputTokens: rawUsage.output_tokens,
      cacheWriteTokens: rawUsage.cache_creation_input_tokens ?? 0,
      cacheReadTokens: rawUsage.cache_read_input_tokens ?? 0,
    }

    const turnCost = calculateCostUSD(model, usage)
    this.lastTurnCostUSD = turnCost
    this.lastTurnUsage = usage

    this.sessionTotalUSD += turnCost
    this.sessionUsage.inputTokens += usage.inputTokens
    this.sessionUsage.outputTokens += usage.outputTokens
    this.sessionUsage.cacheWriteTokens += usage.cacheWriteTokens
    this.sessionUsage.cacheReadTokens += usage.cacheReadTokens
  }

  getLastTurnSummary(): string {
    if (!this.lastTurnUsage) return ''
    const u = this.lastTurnUsage
    const total = u.inputTokens + u.outputTokens + u.cacheWriteTokens + u.cacheReadTokens
    return `Tokens: ${formatTokenCount(total)} | Cost: ${formatCostUSD(this.lastTurnCostUSD)}`
  }

  getSessionSummary(): string {
    const u = this.sessionUsage
    return (
      `Session total: ${formatCostUSD(this.sessionTotalUSD)}\n` +
      `  Input: ${formatTokenCount(u.inputTokens)} | Output: ${formatTokenCount(u.outputTokens)}\n` +
      `  Cache write: ${formatTokenCount(u.cacheWriteTokens)} | Cache read: ${formatTokenCount(u.cacheReadTokens)}`
    )
  }
}

function formatTokenCount(n: number): string {
  return n.toLocaleString('en-US')
}

function formatCostUSD(usd: number): string {
  if (usd >= 0.5) return `$${usd.toFixed(2)}`
  if (usd >= 0.001) return `$${usd.toFixed(4)}`
  return `$${usd.toFixed(6)}`
}
```

The `formatCostUSD` function uses different precision depending on magnitude. `$0.000018` for a two-token exchange is more useful than `$0.00`, and `$1.23` for a large session is more readable than `$1.2300`. This is the same logic in the Claude Code source's `formatCost` function, which switches between fixed-2 and fixed-4 depending on whether the cost exceeds $0.50.

## Marking Content for Caching

Having a cost tracker tells you what you're spending. Getting the cache to hit is what reduces it. You mark content blocks with a `cache_control` annotation:

```typescript
// A system prompt block marked for caching
{
  type: 'text',
  text: 'You are a helpful coding assistant. ...',
  cache_control: { type: 'ephemeral' },
}
```

`ephemeral` is currently the only supported `type` value, despite the name suggesting temporariness — it means "managed by the server". The TTL is either 5 minutes or 1 hour depending on the content size and API tier. You don't control the TTL directly; you just mark the boundary, and the server decides how long to keep it.

The `cache_control` marker tells the API "everything up to and including this block is the prefix to cache". A request can have up to four cache breakpoints. You use at most two in a standard assistant setup:

1. After the system prompt — because this is the largest static block, and it never changes between turns.
2. After the tool schemas — because adding `cache_control` to the last tool definition marks the entire tool list as cached content.

The order matters. The API applies caches greedily from the start of the request — it finds the longest matching cached prefix and uses that. If your system prompt and tools are both marked, and both are in the cache, the API reads both from cache. If only the system prompt is in the cache (tools changed), the system prompt read is cheap and the tools are charged at creation price.

In `src/api.ts`, update the request builder to add cache markers:

```typescript
import type Anthropic from '@anthropic-ai/sdk'

function buildSystemBlocks(systemPrompt: string): Anthropic.TextBlockParam[] {
  return [
    {
      type: 'text',
      text: systemPrompt,
      cache_control: { type: 'ephemeral' },
    },
  ]
}

function buildToolsWithCacheMarker(
  tools: Anthropic.Tool[],
): Anthropic.Tool[] {
  if (tools.length === 0) return tools

  // Add cache_control only to the last tool — this marks the entire
  // tool list as the cached prefix boundary
  return tools.map((tool, i) =>
    i === tools.length - 1
      ? { ...tool, cache_control: { type: 'ephemeral' } }
      : tool,
  )
}
```

Then in the request params assembly:

```typescript
const requestParams: Anthropic.MessageCreateParams = {
  model: resolveModel(config.model),
  max_tokens: config.maxTokens,
  system: buildSystemBlocks(config.systemPrompt),
  tools: buildToolsWithCacheMarker(apiTools),
  messages,
  stream: true,
}
```

The first turn creates the cache. The API pays the 25% premium on the system prompt and tool tokens — you see `cache_creation_input_tokens: 2340` or similar in the usage. Every subsequent turn where neither the system prompt nor tool schemas have changed pays one-tenth of the normal rate — you see `cache_read_input_tokens: 2340` instead.

## Wiring the Tracker Into the Engine

The `CostTracker` belongs on the `QueryEngine` — one instance per session, updated after every turn. Add it to the class:

```typescript
// src/engine.ts
import { CostTracker } from './cost.js'

export class QueryEngine {
  private messages: Anthropic.MessageParam[] = []
  private config: EngineConfig
  private signal: AbortController
  private costTracker = new CostTracker()

  constructor(config: EngineConfig) {
    this.config = config
    this.signal = new AbortController()
  }

  getCostTracker(): CostTracker {
    return this.costTracker
  }

  async *submit(userInput: string): AsyncGenerator<StreamOutput> {
    this.messages.push({ role: 'user', content: userInput })

    // ... existing streaming loop ...

    // After the stream completes, record the turn's cost
    // (request_end event carries the usage object)
  }
}
```

In the stream loop, when you receive a `request_end` event, record the usage:

```typescript
if (event.type === 'request_end') {
  this.costTracker.recordTurn(this.config.model, event.usage)
  yield event
}
```

The `request_end` event you defined in Chapter 8 already carries a `usage` field. The `Usage` type from the SDK has `input_tokens`, `output_tokens`, and optionally `cache_creation_input_tokens` / `cache_read_input_tokens`. The tracker's `recordTurn` method handles the optional fields with `?? 0`.

## Displaying Cost in the Terminal

Add a status line at the bottom of your Ink layout that shows the per-turn cost summary. Create `src/components/CostLine.tsx`:

```tsx
import React from 'react'
import { Box, Text } from 'ink'
import type { CostTracker } from '../cost.js'

interface CostLineProps {
  tracker: CostTracker
  visible: boolean
}

export function CostLine({ tracker, visible }: CostLineProps) {
  if (!visible) return null

  const summary = tracker.getLastTurnSummary()
  if (!summary) return null

  return (
    <Box marginTop={1}>
      <Text dimColor>{summary}</Text>
    </Box>
  )
}
```

In your main `App` component, pass the engine's tracker to the component and toggle its visibility after each response completes. The text renders dimmed — it's bookkeeping, not content. After the session ends (user hits Ctrl+C or types `/exit`), log the session summary:

```tsx
// In the cleanup handler
console.log(engine.getCostTracker().getSessionSummary())
process.exit(0)
```

Run the assistant and ask a question. The first turn shows something like:

```
Tokens: 2,847 | Cost: $0.0043
```

Ask a follow-up without changing anything. The second turn shows:

```
Tokens: 156 | Cost: $0.0003
```

The second number is dramatically lower because 2,340 of those tokens came from the cache at $0.30/Mtok rather than $3/Mtok. The system prompt and tools are being served from cache; only the new user message and response are being billed at full rate.

## What Breaks the Cache

Understanding what invalidates the cache is as important as understanding how to set it. Four things break the cache on the system prompt and tool schemas:

The model changes. Cache keys are model-scoped — a prefix cached for `claude-sonnet-4-6` is not reusable for `claude-opus-4-6`. If your CLI's `--model` flag is used to switch models mid-session, the first request to the new model pays creation price again.

The system prompt text changes, including whitespace. Even a single added character or moved comma creates a different cache key. The Claude Code source has a `promptCacheBreakDetection.ts` module that computes a hash of the system prompt before each request and compares it to the previous hash — if they differ, it logs the break for analytics. The hash comparison uses `Bun.hash()` when available (faster) and falls back to a simple `djb2Hash` otherwise.

Any tool schema changes. When you add a new tool, remove one, or change a tool's description or input schema, the cached prefix that includes tool definitions becomes invalid. In the Claude Code source, `AgentTool` and `SkillTool` embed dynamic lists of subagents and slash commands into their descriptions — which is why those tools frequently trigger cache breaks when the user adds a new skill or opens a new project with different agents available.

Cache TTL expiration. The server evicts cached prefixes after a period of inactivity. Short conversations (under 5 minutes between turns) use a 5-minute TTL; longer-lived sessions can use a 1-hour TTL for larger prefixes. After expiration, the next request is treated as a cache miss and pays creation price. There's no API to check TTL remaining — you only learn the cache expired when you see `cache_creation_input_tokens` appear again in the response usage.

The practical implication is that cache efficiency is highest for assistants with a fixed, small system prompt, a stable set of tools, and multi-turn conversations that proceed within the TTL window. A one-shot query (`my-assistant --print "..."`) gets no cache benefit at all — it creates the cache and never reads it. The session-oriented REPL mode is where caching pays for itself.

## A Note on Designing Prompts for Cache Reuse

The cache cares about where the breakpoint marker is placed, not about what comes before or after it individually. Everything before the marker is treated as a single prefix. This means the order of your system prompt content matters: stable content should come first, dynamic content should come after the marker or not be cached at all.

A system prompt structured as "generic instructions" → `cache_control` → "current date and git status" works well. A system prompt structured as "current date: {date}" → "generic instructions" → `cache_control` does not — the dynamic date at the front changes every day, invalidating the entire prefix even though the instructions didn't change.

If you need to inject truly dynamic context (the contents of a file the user just opened, the output of a shell command), put it in the user message content rather than in the system prompt. The system prompt's cache marker should sit at the end of content that won't change for the life of the session. The user messages are new each turn by definition — they don't need and can't have persistent cache markers.

## The Session-End Report

When the session ends, display the full session breakdown:

```
Session total: $0.0087
  Input: 1,240 | Output: 843
  Cache write: 2,340 | Cache read: 18,720
```

The `Cache read: 18,720` figure shows how many tokens were served from cache across all turns. At $0.30/Mtok versus $3/Mtok, that's the difference between paying $0.005616 and $0.05616 for those tokens — a 10× difference. In a long conversation or a session where the assistant reads and re-reads large files, cache reads become the dominant token bucket, and the savings compound significantly.

The tracker pattern here is simple — two accumulators and a formatter — but it gives the assistant transparency about what it costs to run. Users who want to optimize their usage can see immediately whether changing model, adjusting the system prompt, or reducing tool count affects their spending. And it sets up the telemetry chapter later: the same `UsageSnapshot` type that the `CostTracker` accumulates is what you'll emit as an OpenTelemetry span attribute when you add observability.
