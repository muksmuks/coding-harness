# Model Response Evaluation & Trust

## How Model Text Responses Are (Not) Validated

The short answer: **Claude Code does not validate correctness of the model's text responses.** There is no post-generation evaluator, judge model, confidence scorer, or hallucination detector. Here's what actually happens:

---

### What Determines "Final Response"

`src/query.ts` — `needsFollowUp` flag
- If the response contains `tool_use` blocks → loop continues
- If the response is **pure text** → loop exits, response is shown to user
- That's it. No quality gate.

---

### The Only Built-in Checks

**1. API-level refusal** — `src/services/api/errors.ts` (~line 1184)
- If `stop_reason === 'refusal'`, the response is wrapped as an error
- This is Anthropic's server-side safety filter, not a correctness check

**2. `max_tokens` detection** — `src/services/api/claude.ts` (~line 2266)
- If the model hit its token limit, a telemetry event is logged
- The truncated response is still shown — no recovery or re-generation

**3. Optional Advisor tool** — `src/utils/advisor.ts`
- A second model can be invoked as `server_tool_use` (typically Opus reviewing Sonnet)
- This is **not automatic** — it's gated behind a GrowthBook feature flag experiment
- Even when active, it's advisory, not a hard gate that blocks the response

**4. Stop hooks** — `src/query/stopHooks.ts`
- Fire *after* the response is already shown (memory extraction, prompt suggestions)
- Not a validation mechanism

---

### Detailed Findings

| Concern | File | Lines | Details |
|---------|------|-------|---------|
| stop_reason capture | `src/services/api/claude.ts` | 2238-2247 | Delta extraction from streaming |
| stop_reason in QueryEngine | `src/QueryEngine.ts` | 765-808 | Streaming capture |
| Refusal handling | `src/services/api/errors.ts` | 1184-1207 | `getErrorMessageIfRefusal()` |
| Advisor setup | `src/services/api/claude.ts` | 1070-1120 | Advisor model selection |
| Loop completion | `src/query.ts` | 1062-1357 | `needsFollowUp` decision |
| Stop hooks | `src/query/stopHooks.ts` | 1-200+ | Post-completion lifecycle |
| Thinking support | `src/utils/thinking.ts` | 1-162 | Feature detection |
| Message assembly | `src/query.ts` | 700-890 | Streaming & backfill |

---

### Stop Reason Values

Three stop reasons are handled:
- `'end_turn'` — normal completion, no special handling
- `'max_tokens'` — token limit hit, logged via telemetry, response still shown
- `'refusal'` — triggers `getErrorMessageIfRefusal()`, logs `tengu_refusal_api_response`

---

### Advisor System (Optional)

`src/utils/advisor.ts` and `src/services/api/claude.ts` (~line 1070)

An optional second-model review mechanism:
- Main model generates an `advisor_tool_use` request
- A stronger/different model (e.g. Opus reviewing Sonnet) responds
- Result types: `advisor_result`, `advisor_redacted_result`, `advisor_tool_result_error`
- Controlled by GrowthBook feature flag — **not enabled by default**
- Advisory only — does not block or reject responses

---

### Extended Thinking

`src/utils/thinking.ts`

- Enables chain-of-thought reasoning *inside* the model before it answers
- Thinking blocks are treated as regular content, not verified externally
- Functions: `modelSupportsThinking()`, `modelSupportsAdaptiveThinking()`, `shouldEnableThinkingByDefault()`
- **Not a verification mechanism** — the model reasons internally, but no external checker validates its conclusion

---

### What This Means for Trust

There is **no client-side mechanism** to verify correctness. Trust in the response comes entirely from:

- **Model training** — Claude's RLHF/Constitutional AI training at Anthropic
- **Extended thinking** — chain-of-thought reasoning before answering, unverified externally
- **Agentic tool results** — when the model uses tools (bash, file reads), outputs are grounded in real system state, making those parts verifiable by nature
- **User judgment** — the human in the loop is the final validator

The architecture assumes the model is the source of truth for text responses. Correctness validation is a model-level concern, not a system-level one.

---

## Expanded: The Four Sources of Trust

### 1. Model Training (RLHF / Constitutional AI)

This is the foundational layer — the only mechanism that shapes correctness of pure text responses.

**What it is:**
- **RLHF (Reinforcement Learning from Human Feedback)**: Human raters compare model outputs and reward preferred responses. The model learns through this signal over millions of examples to produce accurate, helpful, well-reasoned answers.
- **Constitutional AI (CAI)**: A set of principles the model is trained to follow — honesty, avoiding harm, acknowledging uncertainty. The model is trained to self-critique against these principles before finalizing outputs.

**What this means in practice:**
- The model's "correctness" is a statistical property baked in at training time — it reflects patterns learned from vast amounts of human knowledge and feedback.
- It has no runtime access to external ground truth. It cannot look up facts mid-response unless it calls a tool.
- It is trained to say "I don't know" or express uncertainty — but this is a learned behavior, not a guaranteed one. It can still confabulate with false confidence.

**What Claude Code does not do:**
- There is no post-training fine-tuning step run by Claude Code itself.
- Claude Code does not send responses back to Anthropic for quality scoring at runtime.
- The codebase has no reference to RLHF, Constitutional AI, or any training pipeline — it purely consumes the already-trained model via API.

**Implication:** The model's training is a one-time, offline trust signal. It cannot adapt to errors made in the current session unless the user explicitly corrects the model in context.

---

### 2. Extended Thinking (`src/utils/thinking.ts`)

Extended thinking gives the model a scratchpad to reason before producing a final answer — but this reasoning is internal and unverified.

**How it works in code:**
- `shouldEnableThinkingByDefault()` (line 146) — thinking is **on by default** unless explicitly disabled via `alwaysThinkingEnabled: false` in settings or `MAX_THINKING_TOKENS=0` in env
- `modelSupportsThinking(model)` (line 90) — enabled for all Claude 4+ models on 1P/Foundry; only Sonnet 4+ and Opus 4+ on Bedrock/Vertex
- `modelSupportsAdaptiveThinking(model)` (line 113) — a newer variant (Opus 4.6 / Sonnet 4.6) where the model chooses its own thinking budget dynamically rather than using a fixed token cap
- `isUltrathinkEnabled()` (line 19) — a GrowthBook-gated build flag that activates when the user types the keyword `ultrathink` in their prompt, triggering extended thinking budget

**Types of thinking config** (`src/utils/thinking.ts` line 10):
```typescript
type ThinkingConfig =
  | { type: 'adaptive' }           // model chooses its own budget (4.6 models)
  | { type: 'enabled'; budgetTokens: number }  // fixed token budget
  | { type: 'disabled' }
```

**Constraints enforced in `src/query.ts` (line 152–163):**
- A message with a thinking/redacted_thinking block must be part of a query where `max_thinking_length > 0`
- A thinking block cannot be the *last* block in a message
- Thinking blocks must be preserved for the entire assistant trajectory (including tool_use + tool_result pairs) — dropping them causes API errors ("thinking blocks cannot be modified")

**What thinking is NOT:**
- The thinking content is not validated by any external system
- Claude Code does not parse thinking blocks to check consistency with the final answer
- There is no "did the reasoning match the conclusion?" check
- Thinking blocks can be **redacted** (`redacted_thinking`) by the API — the client receives an opaque encrypted blob, not readable text

**Implication:** Thinking improves the model's internal reasoning quality (especially on hard multi-step problems), but the client-side code treats thinking blocks purely as passthrough content. They carry cryptographic signatures to prevent tampering, but no semantic validation of whether the reasoning is sound.

---

### 3. Agentic Tool Results (Grounded Execution)

When the model uses tools, its claims become partially verifiable because they are tied to real system outputs.

**How the loop works** (`src/query.ts` line 554–835):
- `needsFollowUp` starts as `false` each iteration
- When the model's response contains a `tool_use` block → `needsFollowUp = true`, loop continues
- The tool executes against the real system (filesystem, shell, etc.)
- The result is fed back as a `tool_result` message
- The model then generates its next response with access to the actual output

**Why this matters for trust:**
- A bash command's output is a ground truth fact — the model cannot fabricate it after execution
- A file read returns the actual bytes on disk
- A web search returns real results
- If the model misinterprets or ignores a tool result, that is visible in the transcript — the raw tool output is shown alongside the model's interpretation

**What is still unverified:**
- The model's *interpretation* of tool results is unvalidated — it could draw wrong conclusions from correct data
- The model chooses *which* tools to call and *what arguments* to pass — these decisions are untrusted and validated only by Zod schema (structural, not semantic)
- Tool results can be large and truncated; the model may miss truncated content
- `src/utils/toolResultStorage.ts` — large results are persisted to disk and replaced with a placeholder; the model may not see the full output

**Token budget pressure** (`src/query/tokenBudget.ts`):
- The `checkTokenBudget()` function monitors token consumption per turn
- If diminishing returns are detected (delta < 500 tokens over 3 consecutive checks), the loop is nudged to stop
- This means a very long agentic task may be cut short before the model reaches a fully grounded conclusion

**Implication:** Tool-grounded responses are the most trustworthy outputs Claude Code produces, but only for the *data* layer — the *reasoning* layer applied to that data remains unverified.

---

### 4. User Judgment (Human in the Loop)

This is the ultimate and only external validator of response correctness.

**How the architecture assumes human oversight:**
- The loop exits and shows the response the moment `needsFollowUp = false` — there is no pause-and-verify step
- Stop hooks (`src/query/stopHooks.ts`) fire *after* the response is shown: memory extraction, prompt suggestions, job classification, auto-dream consolidation — none of these check correctness
- The `preventContinuation` mechanism in stop hooks can halt the *next* action, but cannot retract an already-displayed response

**What the user can do:**
- Correct the model in context — subsequent turns are informed by the correction
- Interrupt mid-stream (abort signal propagated via `toolUseContext.abortController`)
- Review tool outputs directly — the transcript shows raw tool results alongside model interpretation
- Use the `--verbose` / `ctrl+o` transcript view to inspect the full message history including thinking blocks (when not redacted)

**What the user cannot do (architecturally):**
- There is no "flag this response as incorrect" feedback loop back to the model weights at runtime
- There is no session-level confidence score the user can query
- There is no diff between "what the model said" and "what is actually true" — that comparison requires domain knowledge the system doesn't have

**Implication:** User judgment is not a fallback — it is the design. The system is built assuming a human reviews outputs, especially for high-stakes actions. This is why permission modes, `--dangerouslySkipPermissions`, and confirmation prompts exist: the architecture compensates for unverifiable text responses by requiring human approval before *acting* on them.
