# Chapter 33: Performance Optimization

Users notice startup time. A tool that takes two seconds to show its first prompt feels sluggish compared to one that appears in 200ms. The difference is not the AI — both tools wait the same number of milliseconds for the first API response. The difference is everything that happens before the user types: module loading, settings parsing, MCP server connections, language server startup, filesystem walks. These operations are the cold start, and cold start time is entirely within the assistant's control.

The same principle applies inside a session. A terminal UI that re-renders every message in full feels choppy when conversation history grows long. Keystrokes that trigger expensive work on every character — searching a large history, re-evaluating permissions — add perceptible latency. The work is real but it does not all need to happen immediately.

This chapter builds a startup profiler, restructures the initialization sequence around lazy loading, applies virtual scrolling to the terminal output, and adds debouncing to the input pipeline. The end state is a measurably faster assistant that stays fast as the session grows.

## The Startup Profiler

You cannot optimize what you cannot measure. The startup profiler records a timestamp at each phase of initialization and reports where time goes:

```typescript
export class StartupProfiler {
  private checkpoints: Array<{ name: string; time: number }> = []
  private readonly start: number

  constructor() {
    this.start = performance.now()
    this.checkpoints.push({ name: 'profiler_init', time: 0 })
  }

  checkpoint(name: string): void {
    this.checkpoints.push({
      name,
      time: performance.now() - this.start,
    })
  }

  report(): StartupReport {
    const total = performance.now() - this.start
    const phases: Array<{ name: string; durationMs: number; cumulativeMs: number }> = []

    for (let i = 1; i < this.checkpoints.length; i++) {
      const prev = this.checkpoints[i - 1]!
      const curr = this.checkpoints[i]!
      phases.push({
        name: curr.name,
        durationMs: Math.round(curr.time - prev.time),
        cumulativeMs: Math.round(curr.time),
      })
    }

    return { totalMs: Math.round(total), phases }
  }

  print(): void {
    const report = this.report()
    const slowThreshold = 50

    console.error(`\nStartup: ${report.totalMs}ms`)
    for (const phase of report.phases) {
      const marker = phase.durationMs >= slowThreshold ? ' ◀' : ''
      console.error(
        `  ${phase.name.padEnd(35)} ${String(phase.durationMs).padStart(5)}ms  (${phase.cumulativeMs}ms)${marker}`
      )
    }
    console.error('')
  }
}
```

The profiler wraps every phase in `main.ts` with a `checkpoint` call:

```typescript
const profiler = new StartupProfiler()

const { settings } = await loadConfig({ cwd, cliFlags })
profiler.checkpoint('config_loaded')

initFlags(flagClient)
profiler.checkpoint('flags_initialized')

await connectMcpServers(settings.mcpServers)
profiler.checkpoint('mcp_connected')

const lspClient = await startLspClient(cwd)
profiler.checkpoint('lsp_started')

await loadMemory()
profiler.checkpoint('memory_loaded')

renderUI(appState)
profiler.checkpoint('ui_rendered')
```

Running with `CLAUDE_PROFILE_STARTUP=1` prints the report to stderr before the UI appears:

```
Startup: 1,847ms
  config_loaded                          12ms  (12ms)
  flags_initialized                       3ms  (15ms)
  mcp_connected                       1,620ms  (1635ms) ◀
  lsp_started                           180ms  (1815ms) ◀
  memory_loaded                           8ms  (1823ms)
  ui_rendered                            24ms  (1847ms)
```

The `◀` marker flags phases over 50ms. In this trace, MCP server connections dominate — 1,620ms of the 1,847ms total. That is the first optimization target.

## Lazy Module Loading

Node.js and Bun evaluate every `import` at startup. A file that imports twenty modules triggers twenty module evaluations before a single line of application code runs. Most of those modules are not needed until the user's first query.

Lazy imports defer evaluation until the import is actually used:

```typescript
// Eager: evaluated at startup regardless of whether it's needed
import { GrowthBook } from '@growthbook/growthbook'

// Lazy: evaluated only when createFlagClient() is first called
let _GrowthBook: typeof import('@growthbook/growthbook').GrowthBook | null = null

async function getGrowthBook() {
  if (!_GrowthBook) {
    _GrowthBook = (await import('@growthbook/growthbook')).GrowthBook
  }
  return _GrowthBook
}
```

Bun provides a cleaner syntax for lazy module loading via `Bun.lazy`:

```typescript
const { GrowthBook } = Bun.lazy(() => import('@growthbook/growthbook'))
```

`Bun.lazy` returns a proxy that evaluates the import the first time any export is accessed. The module is loaded once and cached; subsequent accesses return the cached value synchronously.

The modules worth lazifying are those with significant initialization cost: tree-sitter (grammar loading), the GrowthBook SDK (feature flag evaluation setup), the OpenTelemetry SDK (tracer initialization), the MCP client library (connection handling). Modules that are on the critical path — the Anthropic SDK, the Ink rendering library, Zod — should remain eager because they are needed before the first render.

The startup profiler makes the lazy/eager decision empirical. Measure first; lazify the slow ones.

## Parallelizing Independent Startup Work

Serial initialization wastes time. If MCP server connections and LSP startup are both slow, running them serially doubles the wait. They have no dependency on each other:

```typescript
// Before: serial
await connectMcpServers(settings.mcpServers)
profiler.checkpoint('mcp_connected')
const lspClient = await startLspClient(cwd)
profiler.checkpoint('lsp_started')

// After: parallel
const [mcpResult, lspResult] = await Promise.allSettled([
  connectMcpServers(settings.mcpServers),
  startLspClient(cwd),
])
profiler.checkpoint('mcp_and_lsp_parallel')

const mcpServers = mcpResult.status === 'fulfilled' ? mcpResult.value : []
const lspClient = lspResult.status === 'fulfilled' ? lspResult.value : null
```

`Promise.allSettled` instead of `Promise.all` ensures that a failing MCP connection does not prevent the LSP client from starting. Individual failures are logged but do not abort startup.

The initialization dependency graph determines what can run in parallel:

```
config_loaded ──┬── flags_initialized ─── userId ──┬── mcp_connected
                │                                   │
                └── lsp_started ────────────────────┤
                                                    │
                └── memory_loaded ─────────────────┘
                                                    │
                                              ui_rendered
```

Config must load first (flags and LSP both depend on settings). Flags need a userId. MCP, LSP, and memory are independent once config and flags are ready. UI renders after all four complete. Two parallel waves replace a serial chain of six.

After parallelization, the same trace looks like:

```
Startup: 412ms
  config_loaded                          12ms  (12ms)
  flags_initialized                       5ms  (17ms)
  mcp_and_lsp_and_memory_parallel       395ms  (412ms) ◀
  ui_rendered                             0ms  (412ms)
```

The wall-clock time drops from 1,847ms to 412ms. MCP still takes 1,620ms of CPU work but it runs concurrently with the 180ms LSP startup, so only the longest path contributes to total time.

## Deferred Non-Critical Work

Some startup work is genuinely optional for the first query. Memory indexing — building a search index over the `~/.claude/memory/` directory — is useful for recall queries but not needed for the first user message. Language server warm-up (opening all project TypeScript files so the server has them in its symbol table) is nice for hover quality but the server can answer queries without it.

Deferred initialization runs after the UI is visible:

```typescript
export function deferUntilIdle(work: () => Promise<void>): void {
  // Run after the current tick completes and the UI has rendered
  setImmediate(async () => {
    try {
      await work()
    } catch (err) {
      // Non-critical deferred work should never crash the session
      logDebug('Deferred work failed:', err)
    }
  })
}

// In main.ts, after UI renders:
deferUntilIdle(async () => {
  await buildMemoryIndex()
  profiler.checkpoint('memory_indexed')
})

deferUntilIdle(async () => {
  await warmUpLspClient(lspClient, cwd)
  profiler.checkpoint('lsp_warmed')
})
```

`setImmediate` yields to the event loop, allowing the Ink render cycle to complete and paint the UI before the deferred work begins. The user sees the prompt before any warm-up happens.

## Virtual Scrolling for Terminal Output

The Ink UI renders conversation history as a list of message components. As the session grows — fifty exchanges, a hundred, a multi-hour work session — the list grows proportionally. Ink re-renders the entire list on each state change. For a 200-message conversation, that means rendering 200 message components on every keypress.

Virtual scrolling renders only the messages visible in the current viewport, plus a small buffer above and below:

```typescript
export function useVirtualScroll(options: {
  items: ConversationMessage[]
  viewportHeight: number
  itemEstimatedHeight: number
  overscan?: number
}): {
  visibleItems: ConversationMessage[]
  totalHeight: number
  offsetY: number
} {
  const { items, viewportHeight, itemEstimatedHeight, overscan = 3 } = options

  const [scrollTop, setScrollTop] = useState(0)

  // Measure actual item heights after render
  const heightCache = useRef(new Map<string, number>())

  const getItemHeight = (item: ConversationMessage): number => {
    return heightCache.current.get(item.id) ?? itemEstimatedHeight
  }

  // Compute cumulative positions
  const positions = useMemo(() => {
    const result: number[] = []
    let offset = 0
    for (const item of items) {
      result.push(offset)
      offset += getItemHeight(item)
    }
    result.push(offset) // sentinel for total height
    return result
  }, [items, heightCache.current.size])

  const totalHeight = positions[positions.length - 1] ?? 0

  // Binary search for the first visible item
  const firstVisible = useMemo(() => {
    let lo = 0, hi = items.length - 1
    while (lo < hi) {
      const mid = (lo + hi) >> 1
      if ((positions[mid + 1] ?? 0) <= scrollTop) lo = mid + 1
      else hi = mid
    }
    return Math.max(0, lo - overscan)
  }, [scrollTop, positions, overscan])

  // Linear scan for the last visible item
  const lastVisible = useMemo(() => {
    const bottom = scrollTop + viewportHeight
    let i = firstVisible
    while (i < items.length && (positions[i] ?? 0) < bottom) i++
    return Math.min(items.length - 1, i + overscan)
  }, [firstVisible, scrollTop, viewportHeight, positions])

  const visibleItems = items.slice(firstVisible, lastVisible + 1)
  const offsetY = positions[firstVisible] ?? 0

  return { visibleItems, totalHeight, offsetY }
}
```

For a 200-message conversation with a 40-line terminal viewport, virtual scrolling renders ~46 messages (40 visible + 3 overscan above + 3 below) instead of 200. Ink re-renders 46 components per keypress instead of 200.

The height cache handles variable-height messages. An assistant message with a code block is taller than a one-line user message. The cache is populated by a measurement pass after render:

```typescript
const MessageComponent = ({
  message,
  onHeightMeasured,
}: {
  message: ConversationMessage
  onHeightMeasured: (id: string, height: number) => void
}) => {
  const ref = useRef<DOMElement>(null)

  useEffect(() => {
    if (ref.current) {
      const height = ref.current.yogaNode?.getComputedHeight() ?? 0
      onHeightMeasured(message.id, height)
    }
  })

  return (
    <Box ref={ref} flexDirection="column">
      <MessageContent message={message} />
    </Box>
  )
}
```

Ink's `yogaNode` exposes the Yoga layout engine's computed dimensions after a layout pass. Heights measured this way are exact, not estimated. On the first render, estimated heights are used; after the first measurement pass, exact heights replace them, and the virtual scroll positions update.

## Debouncing Input Processing

The terminal input handler fires on every keystroke. Several operations triggered by input are expensive if run on every character:

- **History search**: scanning the command history for matches
- **Autocomplete**: prefix-matching against tool names and file paths
- **Permission pre-evaluation**: checking whether the current draft prompt would trigger a permission dialog

These should not run at 10ms intervals while the user types. Debouncing delays execution until the user pauses:

```typescript
export function useDebounced<T>(
  value: T,
  delayMs: number,
): T {
  const [debounced, setDebounced] = useState(value)

  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delayMs)
    return () => clearTimeout(timer)
  }, [value, delayMs])

  return debounced
}
```

Applied to the search input:

```typescript
const [searchQuery, setSearchQuery] = useState('')
const debouncedQuery = useDebounced(searchQuery, 150)

// searchResults only recomputes when debouncedQuery changes (150ms after typing stops)
const searchResults = useMemo(
  () => searchHistory(history, debouncedQuery),
  [history, debouncedQuery],
)
```

150ms is the threshold: fast enough that results appear before the user finishes reading, slow enough that intermediate characters during rapid typing do not each trigger a full search. The raw `searchQuery` drives the visible input without delay; only the expensive search computation is debounced.

Throttling is the complement of debouncing. Where debouncing waits for a pause, throttling enforces a maximum frequency. It is appropriate for operations that should run continuously during user activity but not more often than the display can show:

```typescript
export function useThrottled<T>(
  value: T,
  intervalMs: number,
): T {
  const [throttled, setThrottled] = useState(value)
  const lastUpdate = useRef(0)

  useEffect(() => {
    const now = Date.now()
    const elapsed = now - lastUpdate.current

    if (elapsed >= intervalMs) {
      lastUpdate.current = now
      setThrottled(value)
    } else {
      const timer = setTimeout(() => {
        lastUpdate.current = Date.now()
        setThrottled(value)
      }, intervalMs - elapsed)
      return () => clearTimeout(timer)
    }
  }, [value, intervalMs])

  return throttled
}
```

Throttling is applied to the streaming token display. The Anthropic SDK fires `text` events for every token, which can arrive at 50–100 tokens per second during fast generation. The terminal can only refresh at ~60Hz. Throttling the render to 60Hz — one update per 16ms — means the model's output appears at the display's native rate without dropping frames from excess renders:

```typescript
const [rawStreamedText, setRawStreamedText] = useState('')
const displayedText = useThrottled(rawStreamedText, 16)

// rawStreamedText is set on every token (may arrive 50x/second)
// displayedText is what Ink renders (updates at most 60x/second)
```

## Prompt Cache Reuse Patterns

Prompt caching (chapter 11) saves money and reduces latency by reusing previously computed KV cache entries for the system prompt. The cache hit rate depends on how the system prompt is structured. A system prompt that changes on every turn — by including the current time, a dynamic project file listing, or any per-turn variable — cannot be cached.

The rule for cache-optimal prompts: put stable content first, dynamic content last.

```typescript
// Cache-unfriendly: dynamic content at the start breaks the cache
function buildSystemPrompt(state: AppState): string {
  return [
    `Current time: ${new Date().toISOString()}`,   // changes every second
    `Working directory: ${state.cwd}`,              // stable
    BASE_SYSTEM_PROMPT,                             // stable, longest part
  ].join('\n\n')
}

// Cache-friendly: dynamic content is appended after the stable prefix
function buildSystemPrompt(state: AppState): string {
  return [
    BASE_SYSTEM_PROMPT,                             // stable, longest — always cached
    `Working directory: ${state.cwd}`,              // stable within a session
    `Current time: ${new Date().toISOString()}`,   // dynamic, at the end
  ].join('\n\n')
}
```

The Anthropic API computes the cache key over the prefix of the messages array up to the `cache_control` breakpoint. Content after the breakpoint is not cached. Placing the `cache_control` breakpoint immediately after `BASE_SYSTEM_PROMPT` means the longest, most expensive part to process is cached on the first call and reused on every subsequent call in the session.

For multi-turn conversations, the conversation history is also a caching opportunity. History that has not changed since the last turn can be cached, so the API only processes the new user message and any new tool results:

```typescript
function buildMessages(history: ConversationMessage[], newMessage: UserMessage): Message[] {
  const messages: Message[] = []

  // Mark history up to the last turn as cacheable
  for (let i = 0; i < history.length - 1; i++) {
    messages.push(addCacheControl(history[i]!))
  }

  // The most recent exchange and the new message are not cached
  if (history.length > 0) {
    messages.push(history[history.length - 1]!)
  }
  messages.push(newMessage)

  return messages
}

function addCacheControl(message: ConversationMessage): Message {
  // Only the last content block in a message can carry cache_control
  const content = Array.isArray(message.content) ? [...message.content] : [message.content]
  const last = content[content.length - 1]
  if (last && typeof last === 'object') {
    content[content.length - 1] = { ...last, cache_control: { type: 'ephemeral' } }
  }
  return { ...message, content }
}
```

Cache hits appear in the API response's `usage.cache_read_input_tokens`. The telemetry infrastructure from chapter 31 records these, making cache hit rates queryable across sessions. A cache hit rate below 70% on a long-running session indicates the system prompt structure is suboptimal.

## Measuring the Result

The startup profiler's `report()` method returns structured data that can be written to a file for CI tracking. A startup budget test fails the build if any phase exceeds its threshold:

```typescript
test('startup phases are within budget', async () => {
  const profiler = new StartupProfiler()
  await runStartupSequence(profiler, { cwd: TEST_PROJECT_DIR })
  const report = profiler.report()

  const budgets: Record<string, number> = {
    config_loaded: 50,
    flags_initialized: 20,
    mcp_and_lsp_parallel: 500,
    memory_loaded: 100,
    ui_rendered: 50,
  }

  for (const phase of report.phases) {
    const budget = budgets[phase.name]
    if (budget !== undefined) {
      expect(phase.durationMs).toBeLessThanOrEqual(budget)
    }
  }

  expect(report.totalMs).toBeLessThanOrEqual(600)
})
```

Committing a change that causes MCP connection time to spike from 200ms to 800ms fails this test in CI before it reaches users. Startup time regressions are caught at the same point as behavioral regressions.

The profiler output also ships to telemetry. The `query.turn` span from chapter 31 has a sibling trace: `session.startup`, which carries a `startup_phase.*` attribute for each checkpoint duration. Aggregating these across users shows whether a release introduced a startup regression, which projects trigger slow MCP connections, and whether LSP startup varies by language.

Cold start time is not a one-time optimization. Every new feature added to the initialization sequence is a potential regression. The profiler, the budget tests, and the telemetry trace keep startup time visible as the assistant grows.
