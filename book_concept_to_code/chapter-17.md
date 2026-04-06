# Chapter 17: Schema-Driven Development with Zod

Every tool you've built so far accepts input from the model — a JSON object the model generates from the tool's description. The model tries its best, but it makes mistakes: it quotes a boolean as `"false"` instead of `false`, sends a number as `"30"` instead of `30`, omits a required field, or includes a field that shouldn't exist. Without validation, these errors reach your tool's `call()` function and cause confusing runtime failures.

Zod is the validation layer that sits between the model's output and your tool code. It defines the expected shape of every input with a schema, validates incoming data against that schema at runtime, and provides TypeScript types that precisely match what the schema accepts. By the end of this chapter, every tool input is validated before execution, invalid model output produces helpful error messages that guide the model's retry, and the JSON schemas you send to the API are generated from the same Zod schemas — a single source of truth for what your tools accept.

## Zod From Scratch

A Zod schema is a description of valid data. `z.string()` describes a string. `z.number()` describes a number. `z.object({ name: z.string(), age: z.number() })` describes an object with a string `name` and numeric `age`. These descriptions are composable and produce TypeScript types automatically.

The key operation is `safeParse`. Unlike `parse`, which throws on invalid input, `safeParse` returns a discriminated union:

```typescript
import { z } from 'zod'

const schema = z.object({
  file_path: z.string(),
  old_string: z.string(),
  new_string: z.string(),
})

const result = schema.safeParse(modelOutput)

if (result.success) {
  // result.data is typed as { file_path: string; old_string: string; new_string: string }
  console.log(result.data.file_path)
} else {
  // result.error is a ZodError with structured issue list
  console.log(result.error.issues)
}
```

The `result.success` check is a type narrowing operation. Inside the `if (result.success)` branch, TypeScript knows `result.data` exists and has the type inferred from the schema. In the `else` branch, it knows `result.error` exists. This is the discriminated union pattern from Chapter 3 applied to validation results.

`z.infer<typeof schema>` extracts the TypeScript type that the schema represents:

```typescript
type FileEditInput = z.infer<typeof schema>
// equivalent to: { file_path: string; old_string: string; new_string: string }
```

This is the key benefit: you write the schema once, get runtime validation and a TypeScript type from the same definition. The type never drifts from what the schema actually accepts.

## Building Real Tool Schemas

The schemas in Chapter 9 used a minimal Zod setup. Now that you've built several tools, you can see the full range of patterns they use.

For the `FileEditTool`, the schema uses `z.strictObject` rather than `z.object`. The difference is significant: `z.object` silently drops unrecognized keys, while `z.strictObject` rejects any key not declared in the schema. This matters for tool inputs because the model occasionally hallucinates fields that don't exist — `z.strictObject` surfaces that as a validation error rather than silently discarding the extra data:

```typescript
const editInputSchema = z.strictObject({
  file_path: z.string()
    .describe('Absolute path to the file to modify'),
  old_string: z.string()
    .describe('The text to replace'),
  new_string: z.string()
    .describe('The text to replace it with'),
  replace_all: z.boolean()
    .optional()
    .default(false)
    .describe('Replace all occurrences (default false)'),
})
```

The `.describe()` calls matter here. When you convert this schema to JSON Schema for the API, the descriptions become the `"description"` fields in the tool's input schema. The model reads those descriptions to understand what each field means. Good descriptions reduce hallucinated or incorrect values.

For `GrepTool`, the schema includes numeric flags like `-A`, `-B`, `-C`. These are optional integers:

```typescript
const grepInputSchema = z.strictObject({
  pattern: z.string().describe('Regular expression pattern'),
  path: z.string().optional().describe('File or directory to search'),
  '-A': z.number().int().optional().describe('Lines after each match'),
  '-B': z.number().int().optional().describe('Lines before each match'),
  '-C': z.number().int().optional().describe('Context lines (before and after)'),
  output_mode: z.enum(['content', 'files_with_matches', 'count'])
    .optional()
    .default('files_with_matches'),
})
```

`z.number().int()` validates that the value is not just any number but specifically an integer — fractions like `2.5` are rejected. `z.enum([...])` validates that the value is one of the listed strings exactly.

## The Semantic Coercion Problem

The model occasionally produces valid JSON that doesn't quite match the TypeScript type. The most common case: it quotes a boolean or number. `"replace_all": "false"` is valid JSON, but `z.boolean()` rejects it because the value is a string, not a boolean.

`z.coerce.boolean()` is the tempting fix, but it's wrong. JavaScript's coercion rules turn any non-empty string — including `"false"` — into `true`. So `z.coerce.boolean()` would accept `"false"` but parse it as `true`, silently inverting the intended value.

The fix is `z.preprocess` with an explicit transformation that handles only the exact string literals `"true"` and `"false"`. Create `src/utils/semanticBoolean.ts`:

```typescript
// src/utils/semanticBoolean.ts
export function semanticBoolean<T extends z.ZodType>(
  inner: T = z.boolean() as unknown as T,
) {
  return z.preprocess(
    (v: unknown) => (v === 'true' ? true : v === 'false' ? false : v),
    inner,
  )
}
```

`z.preprocess` runs a transformation before the inner schema validates. If the value is the string `"true"`, convert it to the boolean `true`. If it's `"false"`, convert to `false`. Otherwise pass through unchanged. The inner schema then validates the result — if the model sent `"maybe"`, the preprocess returns `"maybe"` unchanged, and `z.boolean()` rejects it with a clear type error.

One important detail: `.optional()` and `.default()` must go on the `inner` schema, not chained after `semanticBoolean()`. In Zod v4, chaining transformations on a `ZodPipe` (which is what `z.preprocess` returns) widens `z.output<>` to `unknown`, losing the precise type.

```typescript
// Correct:
semanticBoolean(z.boolean().optional())          // → boolean | undefined
semanticBoolean(z.boolean().default(false))      // → boolean

// Wrong — loses type information in Zod v4:
semanticBoolean().optional()                     // → unknown | undefined
```

The same pattern applies to numbers. Create `src/utils/semanticNumber.ts`:

```typescript
// src/utils/semanticNumber.ts
export function semanticNumber<T extends z.ZodType>(
  inner: T = z.number() as unknown as T,
) {
  return z.preprocess((v: unknown) => {
    if (typeof v === 'string' && /^-?\d+(\.\d+)?$/.test(v)) {
      const n = Number(v)
      if (Number.isFinite(n)) return n
    }
    return v
  }, inner)
}
```

The regex `/^-?\d+(\.\d+)?$/` matches only proper decimal number literals — no empty strings, no `null`, no `Infinity`. The `Number.isFinite` check after conversion is redundant for values matching the regex but provides an extra guard.

Apply these to your tool schemas wherever the model might quote a value:

```typescript
const bashInputSchema = z.strictObject({
  command: z.string(),
  timeout: semanticNumber(z.number().int().optional()),
  run_in_background: semanticBoolean(z.boolean().optional()),
})
```

## Lazy Schema Construction

Schema objects in Zod allocate memory and run code at construction time. You can defer that cost with a `lazySchema` memoization helper. Create `src/utils/lazySchema.ts`:

```typescript
// src/utils/lazySchema.ts
export function lazySchema<T>(factory: () => T): () => T {
  let cached: T | undefined
  return () => (cached ??= factory())
}
```

Usage:

```typescript
const inputSchema = lazySchema(() =>
  z.strictObject({
    file_path: z.string(),
    old_string: z.string(),
    new_string: z.string(),
  })
)

// When using lazySchema, the generic changes from Tool<typeof inputSchema>
// to Tool<ReturnType<typeof inputSchema>>, because inputSchema is now a function:
export const FileEditTool: Tool<ReturnType<typeof inputSchema>> = {
  inputSchema: inputSchema(),  // call the function to get the actual Zod schema
  // ...
}
```

The factory runs once, on first access. The memoized result is reused for every subsequent call. This matters for JSON Schema conversion: the `toolsToAPIFormat()` function that feeds schemas to the API calls `zodToJsonSchema()` on each tool's input schema. If the schema object is a new instance each time, the `WeakMap` cache in `zodToJsonSchema` can't find it, and the conversion runs again for every request.

With `lazySchema`, the same Zod object reference is returned on every access, so the `WeakMap` key matches, and JSON Schema conversion runs exactly once per session.

## zodToJsonSchema: The Bridge to the API

The Anthropic API expects tool input schemas as JSON Schema objects, not Zod schemas. Your `toolsToAPIFormat()` function from Chapter 9 needs to convert:

```typescript
// src/utils/zodToJsonSchema.ts
import { toJSONSchema, type ZodTypeAny } from 'zod/v4'

export type JsonSchema = Record<string, unknown>

// WeakMap: key is the Zod schema object, value is the cached JSON Schema
// WeakMap means entries are garbage-collected when the schema is no longer referenced
const cache = new WeakMap<ZodTypeAny, JsonSchema>()

export function zodToJsonSchema(schema: ZodTypeAny): JsonSchema {
  const hit = cache.get(schema)
  if (hit) return hit

  const result = toJSONSchema(schema) as JsonSchema
  cache.set(schema, result)
  return result
}
```

Zod v4 includes `toJSONSchema` natively — no external `zod-to-json-schema` package needed. The `WeakMap` cache ensures the conversion runs at most once per schema object. Because `lazySchema` returns the same reference each time, the cache hit rate is essentially 100% after the first request.

The JSON Schema that comes out of this conversion includes the `description` strings you added with `.describe()`:

```json
{
  "type": "object",
  "properties": {
    "file_path": {
      "type": "string",
      "description": "Absolute path to the file to modify"
    },
    "old_string": {
      "type": "string",
      "description": "The text to replace"
    },
    "new_string": {
      "type": "string",
      "description": "The text to replace it with"
    },
    "replace_all": {
      "type": "boolean",
      "default": false,
      "description": "Replace all occurrences (default false)"
    }
  },
  "required": ["file_path", "old_string", "new_string"],
  "additionalProperties": false
}
```

`z.strictObject` produces `"additionalProperties": false`. Required fields (those without `.optional()` or `.default()`) are listed in `"required"`. This is exactly what the API sends to the model, and the model generates its tool call arguments to match.

## Validating Tool Inputs

In `executeToolCall` from Chapter 9, validation happens between receiving the model's tool call and running the tool's `call()` function. Update it to use the `getAllTools()` registry from `src/tools/index.ts` and the `ToolContext` type from `src/tools/Tool.ts`:

```typescript
import { getAllTools } from '../tools/index.js'
import type { ToolContext, ToolResult } from '../tools/Tool.js'

async function executeToolCall(
  toolCall: { name: string; input: unknown },
  context: ToolContext,
): Promise<ToolResult> {
  const tool = getAllTools().find(t => t.name === toolCall.name)
  if (!tool) {
    return { content: `Unknown tool: ${toolCall.name}`, isError: true }
  }

  // Validate the model's input against the tool's schema
  const parsed = tool.inputSchema.safeParse(toolCall.input)
  if (!parsed.success) {
    return {
      content: formatValidationError(parsed.error, toolCall.name),
      isError: true,
    }
  }

  // parsed.data is now the validated, typed input
  return tool.call(parsed.data, context)
}
```

`formatValidationError` converts Zod's structured error into something the model can act on:

```typescript
import type { ZodError } from 'zod'

function formatValidationError(error: ZodError, toolName: string): string {
  const issues = error.issues.map(issue => {
    const path = issue.path.length > 0
      ? issue.path.join('.')
      : '(root)'
    return `  - ${path}: ${issue.message}`
  })

  return [
    `Invalid input for tool '${toolName}':`,
    ...issues,
  ].join('\n')
}
```

When the model sends `{ "file_path": 123, "old_string": "foo" }` to `FileEditTool`, the validation produces:

```
Invalid input for tool 'Edit':
  - file_path: Expected string, received number
  - new_string: Required
```

The model receives this as the tool result, understands what went wrong, and retries with corrected input. This self-correction loop means most validation failures recover automatically without user intervention.

## Custom Refinements

Zod's built-in validators handle type checking and format validation, but some constraints require custom logic. `.refine()` adds a custom validation function with a specific error message:

```typescript
const filePathSchema = z.string().refine(
  path => require('path').isAbsolute(path),
  { message: 'file_path must be an absolute path' }
)
```

`.superRefine()` is the more powerful form that gives you access to the full Zod issue API, letting you add issues at specific paths within an object:

```typescript
const editSchema = z.strictObject({
  old_string: z.string(),
  new_string: z.string(),
}).superRefine((data, ctx) => {
  if (data.old_string === data.new_string) {
    ctx.addIssue({
      code: z.ZodIssueCode.custom,
      message: 'old_string and new_string must be different',
      path: ['new_string'],
    })
  }
})
```

This is how `FileEditTool` rejects edits where `old_string === new_string` — the model asked for a replacement that doesn't actually change anything. The `.superRefine` catches this at the schema level before the file is read.

## Branded Types for Path Safety

Chapter 3 introduced branded types as a pattern for distinguishing values of the same underlying type. Zod has native support for brands via `.brand()`:

```typescript
const AbsolutePathSchema = z.string()
  .refine(p => require('path').isAbsolute(p), 'Must be an absolute path')
  .brand<'AbsolutePath'>()

type AbsolutePath = z.infer<typeof AbsolutePathSchema>
// AbsolutePath is string & { readonly __brand: 'AbsolutePath' }
```

A function that accepts `AbsolutePath` cannot receive a plain `string` — the TypeScript compiler catches the mismatch. This prevents the class of bugs where a relative path gets passed to a function that assumes absolute paths:

```typescript
function readFile(path: AbsolutePath): Promise<string> { /* ... */ }

const userInput = './src/file.ts'
readFile(userInput)  // TS error: Argument of type 'string' is not assignable to 'AbsolutePath'

const validated = AbsolutePathSchema.parse(userInput)
readFile(validated)  // OK: validated is AbsolutePath
```

The brand disappears at runtime — it's purely a compile-time safety check. The only way to get an `AbsolutePath` value is to pass a string through the schema, which runs the `isAbsolute` validation.

## Lazy Schemas in Practice

Putting it all together, a production tool schema uses `lazySchema`, `semanticBoolean`/`semanticNumber` for model-tolerant coercion, `.describe()` for all fields, and `z.strictObject` to reject hallucinated fields:

```typescript
// src/tools/BashTool.ts
import { z } from 'zod'
import { lazySchema } from '../utils/lazySchema.js'
import { semanticBoolean } from '../utils/semanticBoolean.js'
import { semanticNumber } from '../utils/semanticNumber.js'

const inputSchema = lazySchema(() =>
  z.strictObject({
    command: z.string()
      .describe('The bash command to execute'),
    timeout: semanticNumber(z.number().int().min(1).optional())
      .describe('Optional timeout in milliseconds (max 600000)'),
    description: z.string().optional()
      .describe('Brief description of what this command does'),
    run_in_background: semanticBoolean(z.boolean().optional())
      .describe('Run in background; check output later'),
  })
)

// The Tool generic uses ReturnType because inputSchema is now a function
// export const BashTool: Tool<ReturnType<typeof inputSchema>> = { inputSchema: inputSchema(), ... }
export type BashInput = z.output<ReturnType<typeof inputSchema>>
```

Note `z.output<>` rather than `z.infer<>`. Zod distinguishes between the `input` type (what goes in) and the `output` type (what comes out after transformations). With `semanticBoolean`, the input accepts `boolean | string` but the output is `boolean`. `z.output<>` gives you the post-transformation type — the type that `call()` actually receives. `z.infer<>` is an alias for `z.output<>` in most cases, but being explicit about `z.output` is clearer when preprocessors are involved.

With all tools now using this pattern, the validation layer is consistent across the entire tool registry. The model gets specific, actionable errors when it generates invalid input. Your `call()` functions receive strongly-typed, pre-validated arguments. And the JSON Schema the API uses to instruct the model is generated from the same Zod schemas that validate the response — ensuring the model is always given accurate instructions about what it can send.
