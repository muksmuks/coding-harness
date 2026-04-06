# Chapter 10: Extended Thinking and Reasoning Mode

There's a class of coding problem where a single-shot answer isn't good enough. "Design a caching strategy for our API layer" doesn't have a lookup answer — it requires weighing tradeoffs, considering access patterns, thinking through invalidation, and only then producing a recommendation. Claude's extended thinking mode gives the model dedicated space to do exactly that before it writes a single word of its response.

Extended thinking works by letting the model generate a private reasoning trace first. You don't pay for that reasoning in your context window in the same way; the model uses it internally, and what you receive is a better-considered answer. In the API, a `ThinkingBlock` content block arrives before the final text response, carrying that reasoning. Your assistant can show it, hide it, or use its presence as a signal that this was a hard problem worth rendering differently.

By the end of this chapter, `QueryEngine` accepts a `ThinkingConfig` that controls whether and how deeply the model reasons before responding. The CLI gains a `--think` flag. The terminal UI renders reasoning traces in a dimmed italics style that stays visually distinct from the answer itself.

## Deciding When to Think

Before touching code, it's worth establishing a mental model for when thinking actually helps. The model's default mode — no extended thinking — is fast and works well for questions with a reasonably direct answer: "what does this function return?", "write a test for this method", "explain this error message". For those, extended thinking adds latency without much benefit.

Extended thinking shines on problems that require synthesis across multiple constraints: architectural decisions, refactoring strategies with non-obvious tradeoffs, debugging a symptom that could have several root causes. When a user types `--think` before asking a question, they're signaling "I'm okay waiting; I want the careful answer."

The implementation in the Claude Code source represents this as a three-way type:

```typescript
// src/utils/thinking.ts
type ThinkingConfig =
  | { type: 'adaptive' }
  | { type: 'enabled'; budgetTokens: number }
  | { type: 'disabled' }
```

`disabled` is the baseline — no thinking block, minimal latency. `enabled` with a `budgetTokens` value tells the model "you may use up to N tokens for your reasoning trace". `adaptive` hands the decision entirely to the model: it decides whether this particular prompt needs extended reasoning and how much to use. For an assistant whose users will ask a wide variety of questions, `adaptive` is the most practical default because it doesn't penalize simple queries while still engaging deep reasoning on complex ones.

Add this type to `src/types.ts` alongside the rest of your core types:

```typescript
export type ThinkingConfig =
  | { type: 'adaptive' }
  | { type: 'enabled'; budgetTokens: number }
  | { type: 'disabled' }

export interface EngineConfig {
  model: string
  maxTokens: number
  systemPrompt: string
  thinking: ThinkingConfig
}
```

The default config should use `adaptive`:

```typescript
export const DEFAULT_ENGINE_CONFIG: EngineConfig = {
  model: 'claude-sonnet-4-6',
  maxTokens: 8192,
  systemPrompt: 'You are a helpful coding assistant.',
  thinking: { type: 'adaptive' },
}
```

## The Temperature Constraint

There's a constraint that isn't obvious until you hit it: when extended thinking is active, `temperature` must not be set. The API will reject the request if you pass `temperature` alongside a thinking config, even `temperature: 1` (which would be a no-op anyway, since 1.0 is the default). The model requires exactly this default entropy when running its reasoning chain.

This is the first place in your implementation where a TypeScript type can actually enforce a runtime constraint. The thinking-enabled call site simply omits `temperature` — it never sets it. Your `streamClaude()` function needs to handle this:

```typescript
// src/api.ts
import type { ThinkingConfig } from './types.js'
import type Anthropic from '@anthropic-ai/sdk'

function buildThinkingParam(
  config: ThinkingConfig,
): Anthropic.ThinkingConfigParam | undefined {
  if (config.type === 'disabled') return undefined
  if (config.type === 'adaptive') return { type: 'adaptive' }
  return { type: 'enabled', budget_tokens: config.budgetTokens }
}

export async function* streamClaude(
  messages: Anthropic.MessageParam[],
  config: EngineConfig,
  signal: AbortSignal,
): AsyncGenerator<StreamOutput> {
  const thinkingParam = buildThinkingParam(config.thinking)

  const requestParams: Anthropic.MessageStreamParams = {
    model: resolveModel(config.model),
    max_tokens: config.maxTokens,
    system: config.systemPrompt,
    messages,
    stream: true,
  }

  // Only add thinking when not disabled; never set temperature alongside it
  if (thinkingParam !== undefined) {
    requestParams.thinking = thinkingParam
    // temperature intentionally omitted — defaults to 1.0, which is required
  } else {
    requestParams.temperature = 0.7
  }

  const stream = await client.messages.create(requestParams, { signal })
  // ... rest of streaming loop
}
```

The comment matters here. A future maintainer who sees no `temperature` on the thinking path might add one to be explicit, breaking every thinking-enabled request in the process. The comment makes the omission intentional rather than accidental.

## Streaming Thinking Blocks

The SSE event sequence for a thinking-enabled request has a different shape than the plain text case. The stream delivers content blocks sequentially: a `thinking` block arrives and completes before the `text` block begins. Within the thinking block, deltas arrive as `thinking_delta` events. Within the text block, they arrive as the `text_delta` events you already handle.

Your existing `StreamOutput` discriminated union needs two new members:

```typescript
export type StreamOutput =
  | { type: 'request_start'; model: string }
  | { type: 'text_delta'; text: string }
  | { type: 'thinking_start' }
  | { type: 'thinking_delta'; thinking: string }
  | { type: 'thinking_end'; fullThinking: string }
  | { type: 'tool_call'; name: string; input: unknown }
  | { type: 'request_end'; usage: Usage; stopReason: string }
```

The `thinking_end` event carries the fully accumulated reasoning text. This lets the consumer decide: render it token-by-token as it arrives (good for interactive mode where you want to show the model "working"), or buffer the whole thing and show it only when complete (cleaner for `--print` mode).

Inside the streaming loop, the content block tracker needs to handle the new type. Currently you track the block index and whether it's text or tool input. Now you add a third possibility:

```typescript
// Inside streamClaude, within the for-await loop
let currentBlockType: 'text' | 'tool_use' | 'thinking' | null = null
let thinkingAccumulator = ''

for await (const event of stream) {
  if (event.type === 'content_block_start') {
    currentBlockType = event.content_block.type as typeof currentBlockType
    if (currentBlockType === 'thinking') {
      thinkingAccumulator = ''
      yield { type: 'thinking_start' }
    }
  }

  if (event.type === 'content_block_delta') {
    const delta = event.delta

    if (delta.type === 'thinking_delta') {
      thinkingAccumulator += delta.thinking
      yield { type: 'thinking_delta', thinking: delta.thinking }
    } else if (delta.type === 'text_delta') {
      yield { type: 'text_delta', text: delta.text }
    } else if (delta.type === 'input_json_delta') {
      // ... existing tool input accumulation
    }
  }

  if (event.type === 'content_block_stop') {
    if (currentBlockType === 'thinking') {
      yield { type: 'thinking_end', fullThinking: thinkingAccumulator }
      thinkingAccumulator = ''
    }
    currentBlockType = null
  }
}
```

The TypeScript compiler will enforce that `delta.thinking` only exists when `delta.type === 'thinking_delta'`, which is exactly right. The discriminated union on the SDK's delta types does the work for you here.

## Redacted Thinking

There's a subtlety in the thinking block API that matters for multi-turn conversations. When the model produces a thinking block and you want to include the assistant message in a subsequent turn, you must include the thinking block in the message history verbatim — including its `signature` field. The API uses this signature to verify the thinking block wasn't tampered with. If the thinking block was too long to transmit in full, the API returns a `RedactedThinkingBlock` instead: a summary placeholder with its own signature.

Your message accumulation in `QueryEngine` already stores the full `ContentBlock[]` from each assistant response. As long as you preserve those blocks when building the next request's message array, thinking-enabled multi-turn conversations just work. The shape of the stored message looks like this:

```typescript
// What gets stored in this.messages after a thinking-enabled response
{
  role: 'assistant',
  content: [
    {
      type: 'thinking',
      thinking: '...the full reasoning trace...',
      signature: 'eyJ...',  // Must be preserved verbatim
    },
    {
      type: 'text',
      text: 'Based on my analysis, I recommend...',
    }
  ]
}
```

The `signature` field is opaque — it's a JWT-style token the API issues. Don't log it, don't strip it, don't base64-decode it looking for insights. Just pass it back in the next turn's messages exactly as received.

## Token Budget Calculations

When you use `{ type: 'enabled', budgetTokens: N }`, choosing N requires knowing the model's output limit. Setting `budgetTokens` higher than `maxOutputTokens - 1` isn't useful and wastes money. The Claude Code source handles this in `src/utils/thinking.ts`:

```typescript
export function getMaxThinkingTokensForModel(model: string): number {
  const maxOutput = getMaxOutputTokens(model)  // from your model table
  return maxOutput - 1
}
```

The `-1` is intentional: the budget must be strictly less than `max_tokens` so the model always has at least one token of space to write an answer after finishing its reasoning.

Add this as a helper and use it when building the `enabled` config:

```typescript
export function buildEngineConfig(opts: {
  model: string
  thinkingMode: 'adaptive' | 'enabled' | 'disabled'
}): EngineConfig {
  let thinking: ThinkingConfig

  if (opts.thinkingMode === 'disabled') {
    thinking = { type: 'disabled' }
  } else if (opts.thinkingMode === 'adaptive') {
    thinking = { type: 'adaptive' }
  } else {
    thinking = {
      type: 'enabled',
      budgetTokens: getMaxThinkingTokensForModel(opts.model),
    }
  }

  return { ...DEFAULT_ENGINE_CONFIG, model: opts.model, thinking }
}
```

## Wiring the CLI Flag

The `--think` flag follows the same pattern as `--model` from Chapter 5. Add it to the options definition in `src/cli.ts`:

```typescript
import { Command, Option } from 'commander'

program
  .addOption(
    new Option('--think <mode>', 'enable extended thinking')
      .choices(['enabled', 'adaptive', 'disabled'] as const)
      .default('adaptive'),
  )
```

The `as const` assertion on the choices array narrows the type from `string[]` to `readonly ['enabled', 'adaptive', 'disabled']`, which the TypeScript compiler can use to verify that the `.choices()` argument matches the string literal union in `ThinkingConfig['type']`. Without it, you lose that check.

In the `.action()` handler, pass the thinking mode into your engine config:

```typescript
.action(async (prompt: string | undefined, opts) => {
  const thinkingMode = opts.think as 'enabled' | 'adaptive' | 'disabled'
  const config = buildEngineConfig({ model: opts.model, thinkingMode })
  const engine = new QueryEngine(config)
  // ... rest of action
})
```

## Rendering the Reasoning Trace

The terminal UI needs a way to visually separate the model's reasoning from its answer. The reasoning trace is useful context — it shows what the model considered and rejected before arriving at its recommendation — but it shouldn't dominate the visual hierarchy. The answer is what the user needs; the thinking is supporting material.

Add a `ThinkingDisplay` component to `src/components/ThinkingDisplay.tsx`:

```tsx
import React, { useState } from 'react'
import { Box, Text } from 'ink'

interface ThinkingDisplayProps {
  content: string
  isStreaming: boolean
}

export function ThinkingDisplay({ content, isStreaming }: ThinkingDisplayProps) {
  if (!content && !isStreaming) return null

  return (
    <Box
      flexDirection="column"
      borderStyle="single"
      borderColor="gray"
      paddingX={1}
      marginBottom={1}
    >
      <Text dimColor italic>
        ∴ Reasoning{isStreaming ? '…' : ''}
      </Text>
      {content.length > 0 && (
        <Text dimColor wrap="wrap">
          {content}
        </Text>
      )}
    </Box>
  )
}
```

The `∴` symbol (therefore) visually marks this as inferential content without needing a label like "Thinking:". `dimColor` makes the text noticeably lighter than the main response, and the single-border box provides containment without visual weight. When `isStreaming` is true and `content` is empty — the very beginning of the thinking block — the component renders just the header line with an ellipsis, which gives immediate feedback that the model has started reasoning.

In your main `App` component, add state for the thinking content:

```tsx
const [thinkingContent, setThinkingContent] = useState('')
const [isThinking, setIsThinking] = useState(false)

// In your stream consumer:
for await (const event of engine.submit(input)) {
  if (event.type === 'thinking_start') {
    setIsThinking(true)
    setThinkingContent('')
  } else if (event.type === 'thinking_delta') {
    setThinkingContent(prev => prev + event.thinking)
  } else if (event.type === 'thinking_end') {
    setIsThinking(false)
    // thinkingContent now holds the full trace; keep it displayed
  } else if (event.type === 'text_delta') {
    setResponseText(prev => prev + event.text)
  }
}
```

The render includes `ThinkingDisplay` between the input area and the response text:

```tsx
<Box flexDirection="column">
  <ThinkingDisplay content={thinkingContent} isStreaming={isThinking} />
  <Text>{responseText}</Text>
</Box>
```

When the response completes, both the reasoning trace and the answer are visible. The trace sits above the answer in a dimmed border box; the answer renders in full brightness below it. The user can read the reasoning if they want to understand why, or skip it entirely and focus on the answer.

## Not All Models Think Equally

The SDK and the Claude Code source both check model support before enabling thinking. As of the current generation, `claude-opus-4-6` and `claude-sonnet-4-6` support adaptive thinking. Haiku models do not support the thinking parameter at all and will return an API error if you send it.

A simple guard in your config builder prevents mismatches:

```typescript
const THINKING_CAPABLE_MODELS = new Set([
  'claude-opus-4-6',
  'claude-sonnet-4-6',
])

export function modelSupportsThinking(model: string): boolean {
  const resolved = resolveModel(model)
  return THINKING_CAPABLE_MODELS.has(resolved)
}
```

Use it before constructing the thinking config:

```typescript
if (opts.thinkingMode !== 'disabled' && !modelSupportsThinking(opts.model)) {
  console.error(`Model ${opts.model} does not support extended thinking.`)
  process.exit(1)
}
```

Failing fast with a clear error message is better than letting the request reach the API and getting back a cryptic validation error. The user who types `--think --model haiku` should hear immediately that these two flags are incompatible.

## QueryEngine Integration

The `QueryEngine` class from Chapter 9 needs to carry the `ThinkingConfig` through to `streamClaude`. The engine already holds an `EngineConfig`; thinking is now part of that config, so no new state is needed. The only change is that `submit()` now emits `thinking_start`, `thinking_delta`, and `thinking_end` events that callers need to handle:

```typescript
// src/engine.ts
async *submit(userInput: string): AsyncGenerator<StreamOutput> {
  this.messages.push({ role: 'user', content: userInput })

  const stream = streamClaude(this.messages, this.config, this.signal)

  for await (const event of stream) {
    yield event  // All events, including thinking events, pass through

    // Accumulate assistant content for message history
    if (event.type === 'text_delta') {
      this.pendingText += event.text
    }
    if (event.type === 'request_end') {
      // Commit accumulated message to history
      this.messages.push({
        role: 'assistant',
        content: this.buildAssistantContent(),
      })
      this.pendingText = ''
    }
  }
}
```

The thinking blocks need to be included in `buildAssistantContent()`. They come back from the API as part of the response's content array and need to be passed through to the next turn's message history — including their `signature` field — so the API can verify them.

```typescript
private buildAssistantContent(): Anthropic.ContentBlock[] {
  const blocks: Anthropic.ContentBlock[] = []

  // Accumulated thinking blocks from this turn
  for (const block of this.pendingThinkingBlocks) {
    blocks.push(block)  // includes { type: 'thinking', thinking: '...', signature: '...' }
  }

  // The text response
  if (this.pendingText) {
    blocks.push({ type: 'text', text: this.pendingText })
  }

  this.pendingThinkingBlocks = []
  return blocks
}
```

## Trying It Out

With everything wired up, run the assistant with `adaptive` thinking on a question that actually warrants it:

```
bun run src/cli.ts --think adaptive "design a caching strategy for an API layer that serves both real-time dashboard data and batch analytics queries"
```

The terminal will show the `∴ Reasoning…` block filling in as the model works through the problem — noting access patterns, considering read-through vs write-through, thinking through TTL strategies for different data types, weighing Redis vs in-process caches for the two different query patterns. Then the answer arrives below it, informed by that reasoning.

Compare this to the same question without `--think`:

```
bun run src/cli.ts "design a caching strategy for an API layer"
```

The answer arrives faster and covers the main points, but the tradeoff analysis is shallower. Neither is wrong — it depends on what the user needs. The `--think` flag is an explicit signal from the user that they want the careful, considered answer, and the implementation honors that intention by giving the model dedicated space to reason before it writes.

The pattern of building user intent into the API call — here via the `ThinkingConfig` type that flows from CLI flag to request parameter — is one that scales cleanly. Every new capability the API exposes becomes a discriminated union variant in your types, a new flag in `src/cli.ts`, and a new branch in the request builder. The architecture you've built over these ten chapters handles additions at each layer without requiring rewrites elsewhere.
