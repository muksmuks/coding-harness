# Chapter 3 — Designing Your Type System

> **What you will build in this chapter:**
> `src/types.ts` — the shared type definitions file that every later module
> imports from: Message, Role, ContentBlock, Tool, Config, and AppState shapes.
>
> **TypeScript concepts introduced:** discriminated unions, branded types,
> `as const`, the `satisfies` operator, `DeepImmutable<T>`
>
> **End of chapter:** `src/types.ts` compiles with zero errors and exports
> the core types used in every subsequent chapter.

---

## 3.1 Why a Shared Type File?

`src/main.ts` is 40 lines right now and works fine without explicit types — TypeScript infers everything. That stops working around 400 lines when five different files each grow their own idea of what a "message" looks like. They drift apart silently. You pass the wrong shape to a function and nothing warns you because TypeScript has no single definition to check against.

The fix is a `src/types.ts` that defines every core shape once. Every other file imports from it. Change a type in one place and TypeScript immediately surfaces every callsite that breaks. This chapter builds that file from scratch.

---

## 3.2 Union Types

The simplest type in the system is `Role`. You could declare it as `string`, but then `role: "assisant"` would compile and fail silently at runtime. A union type locks it to exactly the values you mean:

```typescript
// src/types.ts

type Role = "user" | "assistant"
```

The `|` operator means "one of these exact options." TypeScript treats each string literal as its own distinct type, so `"assisant"` is not assignable to `Role` and will be caught at compile time. The same pattern appears throughout the codebase for anything with a fixed set of valid values:

```typescript
type StopReason  = "end_turn" | "tool_use" | "max_tokens" | "stop_sequence"
type Permission  = "allow" | "deny" | "ask"
```

---

## 3.3 Discriminated Unions

Union types over strings are straightforward. The more powerful pattern is a union over *object shapes* — where each variant has different properties. The `ContentBlock` type is a good first example. A message can contain plain text, a tool call request, or a tool result, and each of those looks completely different:

```typescript
type TextBlock = {
  type: "text"       // ← the discriminant field
  text: string
}

type ToolUseBlock = {
  type:  "tool_use"  // ← same field name, different literal value
  id:    string
  name:  string
  input: unknown
}

type ToolResultBlock = {
  type:        "tool_result"
  tool_use_id: string
  content:     string
  is_error?:   boolean
}

type ContentBlock = TextBlock | ToolUseBlock | ToolResultBlock
```

Every variant shares a `type` field — that shared field is the *discriminant*. When you check `block.type`, TypeScript narrows the union to the matching variant and gives you access to only that variant's properties:

```typescript
function printBlock(block: ContentBlock) {
  if (block.type === "text") {
    console.log(block.text)           // ✅ TypeScript knows this is TextBlock
    console.log(block.tool_use_id)    // ❌ error — TextBlock has no tool_use_id
  }

  if (block.type === "tool_use") {
    console.log(block.name, block.id) // ✅ TypeScript knows this is ToolUseBlock
  }
}
```

The discriminant does not have to be a string. In `src/Tool.ts` the Claude Code source uses a boolean `result` field:

```typescript
// src/Tool.ts (lines 95-101)

type ValidationResult =
  | { result: true }
  | { result: false; message: string; errorCode: number }
```

When `result` is `true` there is nothing else — validation passed. When `result` is `false`, both `message` and `errorCode` are required. TypeScript enforces both halves: you cannot access `message` on a successful result, and you cannot omit it on a failed one. The permission system is built on the same idea — every decision is one of three shapes discriminated by a `behavior` field:

```typescript
// src/types/permissions.ts (from the Claude Code source)

type PermissionAllowDecision = { behavior: "allow"; /* allow-specific fields */ }
type PermissionAskDecision   = { behavior: "ask";   /* ask-specific fields */   }
type PermissionDenyDecision  = { behavior: "deny";  /* deny-specific fields */  }

type PermissionDecision =
  | PermissionAllowDecision
  | PermissionAskDecision
  | PermissionDenyDecision
```

Any function that receives a `PermissionDecision` checks `decision.behavior` first, and TypeScript ensures the right properties are accessible in each branch.

---

## 3.4 `as const` and Deriving Types from Values

Suppose you want a list of valid permission modes that you can loop over at runtime *and* use as a precise type at compile time. Writing the list twice — once as an array, once as a union type — means updating both whenever you add a mode. Miss one and they silently diverge.

`as const` collapses this into a single definition. It tells TypeScript to treat an array as a tuple of fixed string literals rather than widening it to `string[]`. From that tuple you can derive the union type directly using `typeof` and an indexed access:

```typescript
const PERMISSION_MODES = [
  "acceptEdits",
  "bypassPermissions",
  "default",
  "dontAsk",
  "plan",
] as const

// Derived automatically — no duplication
type PermissionMode = (typeof PERMISSION_MODES)[number]
// "acceptEdits" | "bypassPermissions" | "default" | "dontAsk" | "plan"
```

`(typeof PERMISSION_MODES)[number]` reads as: "the type you get when you index `PERMISSION_MODES` with any number." Since `PERMISSION_MODES` is a tuple of string literals, indexing it with `number` produces the union of all those literals. The Claude Code source uses this pattern throughout:

```typescript
// src/types/permissions.ts (lines 16-23)

export const EXTERNAL_PERMISSION_MODES = [
  'acceptEdits',
  'bypassPermissions',
  'default',
  'dontAsk',
  'plan',
] as const

export type ExternalPermissionMode = (typeof EXTERNAL_PERMISSION_MODES)[number]
```

At runtime `EXTERNAL_PERMISSION_MODES` is a regular array. At compile time `ExternalPermissionMode` is the exact union of its values. One source, two uses.

---

## 3.5 The `satisfies` Operator

`satisfies` checks whether a value matches a type *without changing what TypeScript infers the value's type to be*. That distinction matters when you want both the safety of a type check and the specificity of inferred literal types.

Consider a record mapping permission modes to display labels. Annotating it with `Record<PermissionMode, string>` checks that every key is present, but widens every value's type to `string`:

```typescript
// With a type annotation — values are widened to string
const LABELS: Record<PermissionMode, string> = {
  acceptEdits:       "Accept edits",
  bypassPermissions: "Bypass all",
  default:           "Default",
  dontAsk:           "Don't ask",
  plan:              "Plan only",
}

type T = typeof LABELS.default  // string  ← lost the literal "Default"
```

With `satisfies`, the check happens at compile time but the inferred type stays narrow:

```typescript
// With satisfies — values stay as their literal types
const LABELS = {
  acceptEdits:       "Accept edits",
  bypassPermissions: "Bypass all",
  default:           "Default",
  dontAsk:           "Don't ask",
  plan:              "Plan only",
} satisfies Record<PermissionMode, string>

type T = typeof LABELS.default  // "Default"  ← preserved
```

The Claude Code source combines `as const` and `satisfies` together when defining lookup tables that need both literal preservation and shape validation:

```typescript
// src/types/permissions.ts (line 36)
] as const satisfies readonly PermissionMode[]

// src/buddy/types.ts (lines 126-131)
export const RARITY_WEIGHTS = {
  common:    60,
  uncommon:  25,
  rare:      10,
  epic:       4,
  legendary:  1,
} as const satisfies Record<Rarity, number>
```

---

## 3.6 Branded Types

TypeScript's type system is *structural* — if two types have the same shape, they are interchangeable. That is almost always what you want, but it creates a silent danger with IDs:

```typescript
function sendMessage(sessionId: string, agentId: string) { ... }

const session = "sess_abc123"
const agent   = "agent_xyz789"

sendMessage(agent, session)  // ✅ compiles fine — both are strings
                             // 💥 but the arguments are backwards
```

Both are `string`, so TypeScript cannot tell them apart. Branded types fix this by intersecting a string with a phantom object type — a property that exists only in the type system, never at runtime:

```typescript
// src/types/ids.ts (from the Claude Code source)

type SessionId = string & { readonly __brand: "SessionId" }
type AgentId   = string & { readonly __brand: "AgentId" }
```

`SessionId` and `AgentId` are still plain strings at runtime — the `__brand` property is never actually on the value. But TypeScript sees them as structurally different and refuses to let you pass one where the other is expected. You cast to a branded type exactly once, at the point where data enters your system:

```typescript
// src/types/ids.ts (from the Claude Code source)

function asSessionId(id: string): SessionId { return id as SessionId }
function asAgentId(id: string): AgentId     { return id as AgentId }
```

Now the earlier mistake is a compile error:

```typescript
const session = asSessionId("sess_abc123")
const agent   = asAgentId("agent_xyz789")

sendMessage(agent, session)  // ❌ AgentId is not assignable to SessionId
sendMessage(session, agent)  // ✅
```

In our project the main candidates are `ToolName` and `MessageId` — two strings that look similar but must never be confused.

---

## 3.7 `DeepImmutable<T>`

The `AppState` object from Chapter 1 must never be mutated directly — only updated through a function that returns a new copy. TypeScript's built-in `Readonly<T>` gets you partway there: it makes every top-level property `readonly`. But it is shallow. Nested objects inside a `Readonly<T>` are still mutable, which means the protection leaks through any nested field.

`DeepImmutable<T>` is a recursive mapped type that applies `readonly` all the way down through every level of nesting:

```typescript
type DeepImmutable<T> =
  T extends (infer U)[]             ? ReadonlyArray<DeepImmutable<U>>
  : T extends Map<infer K, infer V> ? ReadonlyMap<DeepImmutable<K>, DeepImmutable<V>>
  : T extends Set<infer U>          ? ReadonlySet<DeepImmutable<U>>
  : T extends object                ? { readonly [K in keyof T]: DeepImmutable<T[K]> }
  : T
```

Reading each line: if `T` is an array, make it a `ReadonlyArray` of deeply immutable elements. If it is a `Map`, produce a `ReadonlyMap`. If it is a `Set`, produce a `ReadonlySet`. If it is any other object, make every key `readonly` and recurse into each value's type. If `T` is a primitive — string, number, boolean — leave it unchanged.

The Claude Code source applies this to the permission context passed into every tool, so tools can read permissions but never modify them:

```typescript
// src/Tool.ts

type ToolPermissionContext = DeepImmutable<{
  mode:                             PermissionMode
  alwaysAllowRules:                 ToolPermissionRulesBySource
  alwaysDenyRules:                  ToolPermissionRulesBySource
  alwaysAskRules:                   ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
}>
```

Any attempt to write to any property of a `ToolPermissionContext` — at any depth — is a compile-time error.

---

## 3.8 Building `src/types.ts`

With all the pieces in place, here is the full file. Delete everything in `src/types.ts` if it exists and replace it with this:

```typescript
// src/types.ts
// Single source of truth for all core types.
// Every other module imports from here.

// ─── Primitives ────────────────────────────────────────────────────────────

export type Role       = "user" | "assistant"
export type StopReason = "end_turn" | "tool_use" | "max_tokens" | "stop_sequence"
export type Permission = "allow" | "deny" | "ask"

// ─── Branded IDs ───────────────────────────────────────────────────────────

export type ToolName  = string & { readonly __brand: "ToolName" }
export type MessageId = string & { readonly __brand: "MessageId" }

export function asToolName(name: string): ToolName  { return name as ToolName }
export function asMessageId(id: string): MessageId  { return id as MessageId }

// ─── Content Blocks ────────────────────────────────────────────────────────

export type TextBlock = {
  type: "text"
  text: string
}

export type ToolUseBlock = {
  type:  "tool_use"
  id:    string
  name:  ToolName
  input: unknown
}

export type ToolResultBlock = {
  type:        "tool_result"
  tool_use_id: string
  content:     string
  is_error?:   boolean
}

export type ContentBlock = TextBlock | ToolUseBlock | ToolResultBlock

// ─── Messages ──────────────────────────────────────────────────────────────

export type Message = {
  role:    Role
  content: string | ContentBlock[]
}

// ─── Validation ────────────────────────────────────────────────────────────

export type ValidationResult =
  | { result: true }
  | { result: false; message: string; errorCode: number }

// ─── Config ────────────────────────────────────────────────────────────────

export const PERMISSION_MODES = [
  "acceptEdits",
  "bypassPermissions",
  "default",
  "dontAsk",
  "plan",
] as const

export type PermissionMode = (typeof PERMISSION_MODES)[number]

export type Config = {
  model:          string
  maxTokens:      number
  permissionMode: PermissionMode
  verbose:        boolean
}

// ─── Deep Immutability ─────────────────────────────────────────────────────

export type DeepImmutable<T> =
  T extends (infer U)[]             ? ReadonlyArray<DeepImmutable<U>>
  : T extends Map<infer K, infer V> ? ReadonlyMap<DeepImmutable<K>, DeepImmutable<V>>
  : T extends Set<infer U>          ? ReadonlySet<DeepImmutable<U>>
  : T extends object                ? { readonly [K in keyof T]: DeepImmutable<T[K]> }
  : T

// ─── App State ─────────────────────────────────────────────────────────────

export type AppState = DeepImmutable<{
  model:          string
  permissionMode: PermissionMode
  verbose:        boolean
  totalCostUSD:   number
  messages:       Message[]
}>

// ─── API ───────────────────────────────────────────────────────────────────

export type Usage = {
  input_tokens:  number
  output_tokens: number
}

export type ApiResponse = {
  id:          MessageId
  role:        Role
  content:     ContentBlock[]
  stop_reason: StopReason
  usage:       Usage
}
```

Verify it compiles:

```bash
bun tsc --noEmit
```

No errors means every type is consistent. If TypeScript reports something, check that `tsconfig.json` still has `"strict": true` and `"include": ["src/**/*"]`.

---

## 3.9 Updating `main.ts`

Import the new types into `src/main.ts` to replace the implicit SDK types:

```typescript
// src/main.ts

import Anthropic from "@anthropic-ai/sdk"
import type { Message, ApiResponse } from "./types.js"

async function main() {
  const args = process.argv.slice(2)
  const question = args[0]

  if (!question) {
    console.error('Usage: bun run src/main.ts "your question here"')
    process.exit(1)
  }

  const client = new Anthropic()
  console.log("Asking Claude...")

  const messages: Message[] = [
    { role: "user", content: question }
  ]

  try {
    const raw = await client.messages.create({
      model:      "claude-opus-4-6",
      max_tokens: 1024,
      messages,
    })

    const response = raw as unknown as ApiResponse

    for (const block of response.content) {
      if (block.type === "text") {
        console.log("\nClaude:", block.text)
      }
    }

    console.log(
      `\nTokens — input: ${response.usage.input_tokens}, ` +
      `output: ${response.usage.output_tokens}`
    )

  } catch (error) {
    if (error instanceof Anthropic.AuthenticationError) {
      console.error("Error: Invalid API key.")
    } else if (error instanceof Anthropic.RateLimitError) {
      console.error("Error: Rate limit hit. Try again shortly.")
    } else {
      throw error
    }
    process.exit(1)
  }
}

main()
```

Run it and the behaviour is unchanged from Chapter 2 — but every value now has a precise, checked type that the rest of the book builds on:

```bash
bun run src/main.ts "What is a discriminated union?"
```

---

## Chapter Summary

| Concept | What it does |
|---|---|
| Union type | Limits a value to a fixed set of options — typos become compile errors |
| Discriminated union | A union of object shapes sharing one field; TypeScript narrows on that field |
| `as const` | Freezes an array or object as literal types instead of widening to `string` |
| `typeof arr[number]` | Derives a union type from an `as const` array — one source, no duplication |
| `satisfies` | Validates a shape at compile time without widening the inferred literal types |
| Branded types | Phantom `__brand` field makes structurally identical strings distinct |
| `DeepImmutable<T>` | Recursive mapped type — every property at every depth becomes `readonly` |

`src/types.ts` is now the foundation every later chapter imports from. Next we build the terminal UI — the face of the assistant — using React and Ink.
