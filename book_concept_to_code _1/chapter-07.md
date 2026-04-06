# Chapter 7 — Integrating the Anthropic SDK

> **What you will build in this chapter:**
> `src/api.ts` — a production-ready wrapper around the Anthropic SDK with
> model selection, retry logic, token tracking, and typed error handling.
>
> **TypeScript concepts introduced:** `unknown` error handling, class
> `instanceof` checks, recursive type aliases, `Awaited<T>`
>
> **End of chapter:** `src/api.ts` sends messages to Claude with automatic
> retries, model alias resolution, and accurate token counts.

---

## 7.1 From Raw SDK to a Proper Module

In Chapter 2 we called `client.messages.create()` directly inside `main.ts`. That works for a quick experiment but falls apart in a real project. Every component that needs Claude has to create its own `Anthropic` instance, handle its own errors, and know exactly which model string to use. When you want to add retry logic, it would have to go in every one of those places.

The right approach is a thin `src/api.ts` module that owns the client, resolves model aliases, adds retries, tracks token usage, and translates SDK errors into types your application understands. Every other module calls into `api.ts` — none of them touch the SDK directly.

---

## 7.2 Model Aliases

The Anthropic model IDs are long strings like `claude-opus-4-6-20251101`. No one wants to type that. The Claude Code source defines short aliases that resolve to the current best model in each family:

```typescript
// src/utils/model/aliases.ts (from the Claude Code source)

export const MODEL_ALIASES = [
  "sonnet",
  "opus",
  "haiku",
  "best",
] as const

export type ModelAlias = (typeof MODEL_ALIASES)[number]

// ModelSetting is anything the user might type — full ID, alias, or null
export type ModelSetting = string | ModelAlias | null
```

The resolution function maps each alias to the current default model for that family. Using a function rather than a static map means you can swap what "sonnet" means when a new model ships without touching any callsite:

```typescript
// src/utils/model.ts

const DEFAULT_MODELS = {
  opus:   "claude-opus-4-6",
  sonnet: "claude-sonnet-4-6",
  haiku:  "claude-haiku-4-5",
} as const

export function resolveModel(input: ModelSetting): string {
  if (!input) return DEFAULT_MODELS.sonnet

  const normalised = input.trim().toLowerCase()

  switch (normalised) {
    case "opus":   return DEFAULT_MODELS.opus
    case "sonnet": return DEFAULT_MODELS.sonnet
    case "haiku":  return DEFAULT_MODELS.haiku
    case "best":   return DEFAULT_MODELS.opus
    default:       return input  // already a full model ID
  }
}
```

The Claude Code source handles the same idea with `parseUserSpecifiedModel()` in `src/utils/model/model.ts`, plus support for provider-specific IDs for Bedrock and Vertex. Our version keeps it simple for now.

---

## 7.3 Context Windows and Max Tokens

Every model has two token limits you need to know: the **context window** (how much total input it can receive) and the **max output tokens** (how much it can generate in a single response). Both vary by model.

```typescript
// src/utils/model.ts — model capability table

interface ModelLimits {
  contextWindow: number   // maximum input tokens
  maxOutput:     number   // maximum output tokens per response
}

const MODEL_LIMITS: Record<string, ModelLimits> = {
  "claude-opus-4-6":    { contextWindow: 200_000, maxOutput: 128_000 },
  "claude-sonnet-4-6":  { contextWindow: 200_000, maxOutput: 128_000 },
  "claude-haiku-4-5":   { contextWindow: 200_000, maxOutput:  32_000 },
}

export function getModelLimits(model: string): ModelLimits {
  const limits = MODEL_LIMITS[model]
  if (limits) return limits
  // Unknown model — use conservative defaults
  return { contextWindow: 200_000, maxOutput: 8_096 }
}
```

The Claude Code source reads these from `src/utils/context.ts`. For `claude-opus-4-6` and `claude-sonnet-4-6` the upper output limit is 128k tokens, though the default is capped lower. The context window default is 200k, with 1M available via a beta header.

When you call `messages.create()`, you must pass `max_tokens`. Passing the model's absolute maximum is wasteful — the API reserves capacity for that many output tokens. A sensible default is 8,096 for everyday questions, with a way for callers to raise it when needed:

```typescript
export function getDefaultMaxTokens(model: string): number {
  const { maxOutput } = getModelLimits(resolveModel(model))
  // Use a conservative default — callers can raise it explicitly
  return Math.min(8_096, maxOutput)
}
```

---

## 7.4 Token Counting

Every API response includes a `usage` object with the token counts for that request. Tracking these lets you estimate cost and warn when the conversation is approaching the context window limit.

```typescript
// src/types.ts — add to existing types

export interface Usage {
  input_tokens:                number
  output_tokens:               number
  cache_creation_input_tokens?: number  // tokens written to prompt cache
  cache_read_input_tokens?:     number  // tokens read from prompt cache
}

export interface RequestStats {
  usage:          Usage
  model:          string
  durationMs:     number
  costUSD:        number
}
```

Cost calculation uses the published per-token pricing. The Claude Code source tracks this in `src/utils/cost.ts`:

```typescript
// src/utils/cost.ts

interface ModelPricing {
  inputPer1M:        number   // USD per 1M input tokens
  outputPer1M:       number   // USD per 1M output tokens
  cacheWritePer1M?:  number
  cacheReadPer1M?:   number
}

const PRICING: Record<string, ModelPricing> = {
  "claude-opus-4-6":   { inputPer1M: 15.00, outputPer1M: 75.00 },
  "claude-sonnet-4-6": { inputPer1M:  3.00, outputPer1M: 15.00 },
  "claude-haiku-4-5":  { inputPer1M:  0.80, outputPer1M:  4.00 },
}

export function calculateCost(usage: Usage, model: string): number {
  const pricing = PRICING[model] ?? PRICING["claude-sonnet-4-6"]!
  const inputCost  = (usage.input_tokens  / 1_000_000) * pricing.inputPer1M
  const outputCost = (usage.output_tokens / 1_000_000) * pricing.outputPer1M
  return inputCost + outputCost
}
```

---

## 7.5 Typed Error Handling

The Anthropic SDK throws typed error classes. Rather than catching a generic `Error` and inspecting its message string, you can use `instanceof` to branch on the exact error type. But there is a subtlety: in `catch` blocks, TypeScript types the caught value as `unknown`, not `Error`. You must narrow it before accessing any properties.

`unknown` is stricter than `any`. With `any`, TypeScript lets you access `.message`, `.status`, and anything else without checking. With `unknown`, you must prove the type first. This catches a whole class of bugs where you assumed the thrown value was an `Error` instance when it could be a string, a number, or any other value:

```typescript
// ❌ With any — compiles but can crash at runtime
catch (e: any) {
  console.log(e.message)   // what if e is a string?
}

// ✅ With unknown — TypeScript forces you to check first
catch (e: unknown) {
  if (e instanceof Error) {
    console.log(e.message)  // safe — TypeScript knows e is Error
  }
}
```

The SDK exports specific error classes you can check with `instanceof`:

```typescript
// src/api.ts

import Anthropic, {
  APIError,
  APIConnectionError,
  AuthenticationError,
  RateLimitError,
} from "@anthropic-ai/sdk"

export type ApiCallError =
  | { kind: "auth";        message: string }
  | { kind: "rate_limit";  retryAfterMs: number | null }
  | { kind: "overloaded";  message: string }
  | { kind: "connection";  message: string }
  | { kind: "api";         status: number; message: string }
  | { kind: "aborted" }
  | { kind: "unknown";     error: unknown }

export function classifyError(error: unknown): ApiCallError {
  if (error instanceof AuthenticationError) {
    return { kind: "auth", message: error.message }
  }

  if (error instanceof RateLimitError) {
    const retryAfter = error.headers?.get("retry-after")
    const retryAfterMs = retryAfter ? parseInt(retryAfter, 10) * 1000 : null
    return { kind: "rate_limit", retryAfterMs }
  }

  if (error instanceof APIError && error.status === 529) {
    return { kind: "overloaded", message: "API is overloaded, try again shortly" }
  }

  if (error instanceof APIConnectionError) {
    return { kind: "connection", message: error.message }
  }

  if (error instanceof APIError && error.name === "APIUserAbortError") {
    return { kind: "aborted" }
  }

  if (error instanceof APIError) {
    return { kind: "api", status: error.status ?? 0, message: error.message }
  }

  return { kind: "unknown", error }
}
```

Every callsite that catches an API error gets back a discriminated union — the same pattern from Chapter 3 — which TypeScript uses to ensure every case is handled.

---

## 7.6 Retry Logic with Exponential Backoff

Transient errors — rate limits (429), server overload (529), and connection drops — are worth retrying automatically. The pattern is **exponential backoff with jitter**: wait a little, try again. If it fails again, wait longer. Add a small random amount (jitter) to each delay so that many concurrent clients do not all retry at the exact same moment and cause another spike.

The Claude Code source implements this in `src/services/api/withRetry.ts` with up to 10 retries and a 500ms base delay. Our version is simpler:

```typescript
// src/api.ts

const MAX_RETRIES  = 5
const BASE_DELAY   = 500    // ms
const MAX_DELAY    = 30_000 // ms

function getRetryDelay(attempt: number, retryAfterMs: number | null): number {
  if (retryAfterMs !== null) return retryAfterMs

  // Exponential: 500ms, 1s, 2s, 4s, 8s …
  const exponential = BASE_DELAY * Math.pow(2, attempt - 1)
  const capped       = Math.min(exponential, MAX_DELAY)
  const jitter       = Math.random() * 0.25 * capped   // ±25% randomness
  return Math.floor(capped + jitter)
}

function isRetryable(error: ApiCallError): boolean {
  return (
    error.kind === "rate_limit" ||
    error.kind === "overloaded" ||
    error.kind === "connection"
  )
}

async function sleep(ms: number): Promise<void> {
  return new Promise(resolve => setTimeout(resolve, ms))
}
```

The retry wrapper takes any async function and retries it according to those rules:

```typescript
// src/api.ts

async function withRetry<T>(
  fn:     () => Promise<T>,
  signal?: AbortSignal,
): Promise<T> {
  let attempt = 0

  while (true) {
    try {
      return await fn()
    } catch (raw: unknown) {
      const error = classifyError(raw)

      // Aborted — do not retry
      if (error.kind === "aborted" || signal?.aborted) {
        throw raw
      }

      // Non-retryable — surface immediately
      if (!isRetryable(error)) {
        throw raw
      }

      attempt++
      if (attempt > MAX_RETRIES) {
        throw raw
      }

      const delayMs = getRetryDelay(
        attempt,
        error.kind === "rate_limit" ? error.retryAfterMs : null,
      )

      await sleep(delayMs)
    }
  }
}
```

`withRetry<T>` is generic — `T` is the return type of `fn`. TypeScript infers it automatically so callers get back the right type with no extra annotation.

---

## 7.7 The API Client Singleton

The Anthropic client is stateless once created, so one instance per process is enough. Creating it inside every call would be wasteful. A module-level singleton works well:

```typescript
// src/api.ts

import Anthropic from "@anthropic-ai/sdk"
import { name as pkgName, version as pkgVersion } from "../package.json"

let _client: Anthropic | null = null

function getClient(): Anthropic {
  if (!_client) {
    _client = new Anthropic({
      // Reads ANTHROPIC_API_KEY from the environment automatically
      maxRetries: 0,  // We handle retries ourselves in withRetry()
      timeout:    600_000,  // 10 minutes — long tool calls need this
      defaultHeaders: {
        "User-Agent":  `${pkgName}/${pkgVersion}`,
        "x-app":       "my-assistant",
      },
    })
  }
  return _client
}
```

Setting `maxRetries: 0` disables the SDK's built-in retry logic — we control retries ourselves in `withRetry()` so we can track attempts, log them, and surface the right error type to callers.

---

## 7.8 Putting It Together

Here is the complete `src/api.ts`:

```typescript
// src/api.ts

import Anthropic, {
  APIError,
  APIConnectionError,
  AuthenticationError,
  RateLimitError,
} from "@anthropic-ai/sdk"
import type { MessageParam } from "@anthropic-ai/sdk/resources/messages.js"
import type { Message, Usage, ApiResponse } from "./types.js"
import { resolveModel, getDefaultMaxTokens } from "./utils/model.js"
import { calculateCost }                      from "./utils/cost.js"

// ── Client singleton ────────────────────────────────────────────────────────

let _client: Anthropic | null = null

function getClient(): Anthropic {
  if (!_client) {
    _client = new Anthropic({
      maxRetries: 0,
      timeout:    600_000,
      defaultHeaders: { "x-app": "my-assistant" },
    })
  }
  return _client
}

// ── Error classification ────────────────────────────────────────────────────

export type ApiCallError =
  | { kind: "auth";       message: string }
  | { kind: "rate_limit"; retryAfterMs: number | null }
  | { kind: "overloaded"; message: string }
  | { kind: "connection"; message: string }
  | { kind: "api";        status: number; message: string }
  | { kind: "aborted" }
  | { kind: "unknown";    error: unknown }

export function classifyError(error: unknown): ApiCallError {
  if (error instanceof AuthenticationError)
    return { kind: "auth", message: error.message }

  if (error instanceof RateLimitError) {
    const retryAfter   = error.headers?.get("retry-after")
    const retryAfterMs = retryAfter ? parseInt(retryAfter, 10) * 1000 : null
    return { kind: "rate_limit", retryAfterMs }
  }

  if (error instanceof APIError && error.status === 529)
    return { kind: "overloaded", message: "API overloaded" }

  if (error instanceof APIConnectionError)
    return { kind: "connection", message: error.message }

  if (error instanceof APIError && error.name === "APIUserAbortError")
    return { kind: "aborted" }

  if (error instanceof APIError)
    return { kind: "api", status: error.status ?? 0, message: error.message }

  return { kind: "unknown", error }
}

// ── Retry ───────────────────────────────────────────────────────────────────

const MAX_RETRIES = 5
const BASE_DELAY  = 500
const MAX_DELAY   = 30_000

function getRetryDelay(attempt: number, retryAfterMs: number | null): number {
  if (retryAfterMs !== null) return retryAfterMs
  const exp    = BASE_DELAY * Math.pow(2, attempt - 1)
  const capped = Math.min(exp, MAX_DELAY)
  return Math.floor(capped + Math.random() * 0.25 * capped)
}

async function withRetry<T>(fn: () => Promise<T>, signal?: AbortSignal): Promise<T> {
  let attempt = 0
  while (true) {
    try {
      return await fn()
    } catch (raw: unknown) {
      const err = classifyError(raw)
      if (err.kind === "aborted" || signal?.aborted) throw raw
      if (err.kind !== "rate_limit" && err.kind !== "overloaded" && err.kind !== "connection")
        throw raw
      if (++attempt > MAX_RETRIES) throw raw
      await new Promise(r => setTimeout(
        r, getRetryDelay(attempt, err.kind === "rate_limit" ? err.retryAfterMs : null)
      ))
    }
  }
}

// ── Public API ──────────────────────────────────────────────────────────────

export interface CallOptions {
  model?:      string
  maxTokens?:  number
  system?:     string
  signal?:     AbortSignal
}

export interface CallResult {
  content:   string
  model:     string
  usage:     Usage
  costUSD:   number
  durationMs: number
}

export async function callClaude(
  messages: Message[],
  options:  CallOptions = {},
): Promise<CallResult> {
  const model     = resolveModel(options.model ?? null)
  const maxTokens = options.maxTokens ?? getDefaultMaxTokens(model)
  const started   = Date.now()

  const raw = await withRetry(
    () => getClient().messages.create({
      model,
      max_tokens: maxTokens,
      messages:   messages as MessageParam[],
      ...(options.system && { system: options.system }),
    }, { signal: options.signal }),
    options.signal,
  )

  const textBlock = raw.content.find(b => b.type === "text")
  const content   = textBlock?.type === "text" ? textBlock.text : ""

  const usage: Usage = {
    input_tokens:  raw.usage.input_tokens,
    output_tokens: raw.usage.output_tokens,
  }

  return {
    content,
    model,
    usage,
    costUSD:    calculateCost(usage, model),
    durationMs: Date.now() - started,
  }
}
```

Update `src/main.ts` to use the new module:

```typescript
// src/main.ts — now a thin wrapper over api.ts

import { callClaude }  from "./api.js"
import type { Message } from "./types.js"

export async function askClaude(
  prompt:  string,
  options: { model?: string; signal?: AbortSignal } = {},
): Promise<string> {
  const messages: Message[] = [{ role: "user", content: prompt }]
  const result = await callClaude(messages, options)
  return result.content
}
```

Test it:

```bash
bun run src/main.ts "What is exponential backoff?"
```

If you kill and restart quickly while a request is in flight, the `AbortController` from Chapter 6 will cancel it cleanly and `classifyError` will return `{ kind: "aborted" }`.

---

## Chapter Summary

| Concept | What it does |
|---|---|
| Model aliases | Short names (`"sonnet"`, `"opus"`) resolved to full model IDs at call time |
| Context window | Per-model input token limit — 200k default, 1M with beta header |
| Max output tokens | Per-model output cap — passed as `max_tokens` in every request |
| `unknown` in catch | Forces explicit type narrowing before accessing error properties |
| `instanceof` narrowing | Checks SDK error classes to produce a typed `ApiCallError` union |
| Exponential backoff | Delay doubles each retry attempt, capped at 30s, with ±25% jitter |
| Jitter | Random variation prevents thundering-herd when many clients retry simultaneously |
| `withRetry<T>` generic | `T` inferred from `fn` — callers get the right return type automatically |
| Client singleton | One `Anthropic` instance per process — created on first use |
| `maxRetries: 0` | Disables SDK built-in retries so our `withRetry()` has full control |
| `Usage` tracking | Input, output, cache tokens from every response — feeds cost calculation |
| `Awaited<T>` | TypeScript utility that unwraps the resolved type of a Promise |

Next chapter we add streaming — instead of waiting for the full response, we print each token the moment it arrives.
