# Chapter 32: Feature Flags with GrowthBook

Shipping a new feature to all users simultaneously is a bet. If the feature has a bug, every user hits it. If the new tool is slower than expected, every query suffers. If the revised prompt produces worse output for certain project types, every affected user sees the regression at the same moment. The alternative is to ship incrementally: deploy the code with the new feature gated off, then turn it on for 1% of users, then 10%, then 50%, watching metrics at each stage and rolling back immediately if something goes wrong.

Feature flags make this possible without code changes or redeployments. The flag evaluation happens at runtime — the assistant checks whether the flag is enabled for the current user, in the current environment, and acts accordingly. Turning a flag on means updating a value in a dashboard, not pushing a commit.

The assistant uses GrowthBook, an open-source feature flag and experimentation platform. GrowthBook can run entirely locally — the flag definitions live in a JSON file on disk, with no server required — or it can connect to the GrowthBook API for centralized management and real-time updates. Both modes use the same SDK and the same `feature()` call in code.

## What Feature Flags Are For

Three uses appear throughout the codebase, each with a distinct character.

**Rollouts** gate new functionality behind a flag so it can be enabled gradually. A new tool that is ready for production but untested at scale ships behind `new_tool_enabled`. The flag starts off. A small percentage of users gets it enabled. If error rates stay flat, the percentage increases. If something goes wrong, the flag flips off in seconds.

**Experiments** split users into groups that receive different behavior. A flag named `extended_thinking_prompt` might expose 50% of users to a revised system prompt and the other 50% to the original. Telemetry records which group each user is in; analysis determines which prompt produces better outcomes. Experiments require randomization — the same user must consistently land in the same group, but different users must be distributed across groups.

**Kill switches** disable features that are misbehaving in production. A tool that starts producing errors at scale can be disabled without a deployment by flipping its kill switch flag. Kill switches are always-on flags evaluated in the negative: `if (!feature('web_fetch_enabled')) return disabled result`.

## The GrowthBook SDK

The GrowthBook SDK for JavaScript/TypeScript takes a features JSON object and a context that describes the current user or environment. Every `isOn` call evaluates the flag rules against the context and returns a boolean:

```typescript
import { GrowthBook } from '@growthbook/growthbook'

export function createFlagClient(options: {
  featuresJson: FeaturesJSON
  userId: string
  attributes: Record<string, string | number | boolean>
}): GrowthBook {
  const gb = new GrowthBook({
    features: options.featuresJson,
    attributes: {
      id: options.userId,
      ...options.attributes,
    },
    trackingCallback: (experiment, result) => {
      // Called when a user is assigned to an experiment group
      recordExperimentAssignment(experiment.key, result.variationId, options.userId)
    },
  })

  return gb
}
```

`attributes` is the evaluation context — the facts about the current session that flag rules are evaluated against. Attributes can include anything: the user ID for consistent hashing, the platform (`darwin`, `linux`, `win32`), the project type (`typescript`, `rust`, `python`), whether the session is interactive, the assistant version. Flag rules in the GrowthBook dashboard can target any of these attributes.

`trackingCallback` fires when a user is assigned to an A/B experiment. Recording the assignment in telemetry (chapter 31's span infrastructure) ties experiment group membership to outcome metrics — without this, you can run an experiment but not analyze it.

## The Features JSON

The features JSON is the source of truth for all flag definitions. In local mode it lives at `~/.claude/features.json`. In connected mode it is fetched from the GrowthBook API and cached locally:

```typescript
export type FeaturesJSON = Record<string, FeatureDefinition>

export type FeatureDefinition = {
  defaultValue: unknown
  rules?: Array<{
    condition?: Record<string, unknown>
    force?: unknown
    variations?: unknown[]
    weights?: number[]
    hashAttribute?: string
    coverage?: number
    key?: string
  }>
}
```

A minimal features file for development:

```json
{
  "web_fetch_enabled": {
    "defaultValue": true
  },
  "extended_thinking_enabled": {
    "defaultValue": false,
    "rules": [
      {
        "condition": { "env": "development" },
        "force": true
      },
      {
        "condition": { "betaUser": true },
        "force": true
      }
    ]
  },
  "new_agent_tool_prompt": {
    "defaultValue": "v1",
    "rules": [
      {
        "variations": ["v1", "v2"],
        "weights": [0.5, 0.5],
        "hashAttribute": "id",
        "key": "agent_prompt_experiment"
      }
    ]
  },
  "coordinator_mode": {
    "defaultValue": false,
    "rules": [
      {
        "condition": { "platform": { "$ne": "win32" } },
        "coverage": 1.0,
        "force": true
      }
    ]
  }
}
```

`web_fetch_enabled` is always on — a simple default-value flag, acting as a kill switch that can be flipped off in emergencies. `extended_thinking_enabled` is off by default but forced on for the development environment and for beta users. `new_agent_tool_prompt` is a 50/50 experiment over two prompt variants, using the user ID as the hash attribute so the same user always sees the same variant. `coordinator_mode` is on for all non-Windows platforms.

## The `feature()` Function

The assistant's `feature()` function is the single call site for flag evaluation throughout the codebase:

```typescript
let globalClient: GrowthBook | null = null

export function initFlags(client: GrowthBook): void {
  globalClient = client
}

export function feature(flagName: string): boolean {
  if (globalClient === null) {
    // Before initialization, check the hardcoded development overrides
    return DEV_OVERRIDES[flagName] ?? false
  }
  return globalClient.isOn(flagName)
}

export function featureValue<T>(flagName: string, fallback: T): T {
  if (globalClient === null) {
    return (DEV_OVERRIDES[flagName] as T) ?? fallback
  }
  const value = globalClient.getFeatureValue(flagName, fallback)
  return value as T
}
```

`feature()` is intentionally minimal. It takes a string flag name and returns a boolean. No options, no context overrides — the evaluation context was established once when `initFlags` was called, and all subsequent calls evaluate against that context. This keeps call sites clean:

```typescript
if (feature('extended_thinking_enabled')) {
  params.thinking = { type: 'enabled', budget_tokens: 10_000 }
}
```

`featureValue()` handles non-boolean flags — flags whose value is a string (selecting between prompt variants), a number (controlling a parameter), or an object (providing a configuration block):

```typescript
const promptVariant = featureValue<'v1' | 'v2'>('new_agent_tool_prompt', 'v1')
const systemPrompt = promptVariant === 'v2' ? AGENT_PROMPT_V2 : AGENT_PROMPT_V1
```

`DEV_OVERRIDES` is a hardcoded object of flags that should be on during development regardless of the features file. It prevents the features file from being required to exist for local development:

```typescript
const DEV_OVERRIDES: Record<string, unknown> = {
  coordinator_mode: true,
  extended_thinking_enabled: true,
}
```

Development overrides only apply before `initFlags` is called. Once the client is initialized, all flag evaluations go through GrowthBook's rule evaluation engine, including any overrides in the features file for the development environment.

## Environment Variable Overrides

Flags need to be overrideable without touching the features file, for testing and for CI pipelines that want to enable specific features without connecting to GrowthBook. Environment variable overrides are evaluated after GrowthBook's rules and take precedence over everything:

```typescript
export function feature(flagName: string): boolean {
  // Check environment variable override first
  const envKey = `CLAUDE_FLAG_${flagName.toUpperCase().replace(/-/g, '_')}`
  const envValue = process.env[envKey]
  if (envValue !== undefined) {
    return envValue === '1' || envValue.toLowerCase() === 'true'
  }

  if (globalClient === null) {
    return DEV_OVERRIDES[flagName] ?? false
  }

  return globalClient.isOn(flagName)
}
```

`CLAUDE_FLAG_EXTENDED_THINKING_ENABLED=1` enables the `extended_thinking_enabled` flag regardless of what the features file says. `CLAUDE_FLAG_WEB_FETCH_ENABLED=0` disables `web_fetch_enabled` even if its default value is `true`. This makes CI testing of specific flag combinations straightforward:

```bash
CLAUDE_FLAG_NEW_AGENT_TOOL_PROMPT=v2 bun test src/agent.test.ts
```

The uppercase-with-underscore convention is consistent with standard environment variable naming. The `replace(/-/g, '_')` handles flag names that use hyphens — `new-agent-tool-prompt` and `new_agent_tool_prompt` map to the same environment variable.

## Fetching Flags from the GrowthBook API

For a connected deployment, the features file is fetched from the GrowthBook API at startup and refreshed periodically. This lets flag changes take effect without restarting the assistant:

```typescript
export async function loadFeaturesFromApi(options: {
  apiHost: string
  clientKey: string
  cacheFile: string
  ttlMs?: number
}): Promise<FeaturesJSON> {
  const ttl = options.ttlMs ?? 60_000

  // Serve from cache if fresh
  try {
    const cached = JSON.parse(await fs.readFile(options.cacheFile, 'utf-8')) as {
      fetchedAt: number
      features: FeaturesJSON
    }
    if (Date.now() - cached.fetchedAt < ttl) {
      return cached.features
    }
  } catch {
    // No cache or stale — fall through to fetch
  }

  const url = `${options.apiHost}/api/features/${options.clientKey}`

  try {
    const response = await fetch(url, {
      headers: { 'Accept': 'application/json' },
      signal: AbortSignal.timeout(5_000),
    })

    if (!response.ok) {
      throw new Error(`GrowthBook API returned ${response.status}`)
    }

    const data = await response.json() as { features: FeaturesJSON }

    await fs.writeFile(
      options.cacheFile,
      JSON.stringify({ fetchedAt: Date.now(), features: data.features }),
    )

    return data.features
  } catch (err) {
    // On fetch failure, use cached data even if stale
    try {
      const cached = JSON.parse(await fs.readFile(options.cacheFile, 'utf-8')) as {
        features: FeaturesJSON
      }
      return cached.features
    } catch {
      // No cache at all — return empty features (all defaults)
      return {}
    }
  }
}
```

The cache-then-fetch pattern ensures startup is never blocked by a slow network request. The cached file is read first; if it is fresh (within the TTL), the API is not contacted. If the API call fails, the stale cache is used rather than returning empty features. The fallback hierarchy — fresh cache → API → stale cache → empty — means the assistant degrades gracefully in every network condition.

The five-second `AbortSignal.timeout(5_000)` prevents the startup sequence from hanging indefinitely if the GrowthBook API is unreachable. Feature flag fetching must not block the session from starting.

## Real-Time Updates

After startup, a background poll keeps the features current:

```typescript
export function startFlagPolling(options: {
  apiHost: string
  clientKey: string
  cacheFile: string
  intervalMs?: number
  onUpdate?: (features: FeaturesJSON) => void
}): () => void {
  const interval = options.intervalMs ?? 60_000

  const timer = setInterval(async () => {
    try {
      const features = await loadFeaturesFromApi({
        apiHost: options.apiHost,
        clientKey: options.clientKey,
        cacheFile: options.cacheFile,
        ttlMs: 0, // Force a fetch on each poll interval
      })

      if (globalClient) {
        globalClient.setFeatures(features)
        options.onUpdate?.(features)
      }
    } catch {
      // Polling errors are non-fatal
    }
  }, interval)

  return () => clearInterval(timer)
}
```

`globalClient.setFeatures(features)` updates the GrowthBook client's feature definitions in place without creating a new client. Subsequent `feature()` calls evaluate against the new definitions. The update is atomic from the SDK's perspective — there is no window where some calls see the old definitions and others see the new ones.

The `onUpdate` callback lets the session respond to flag changes. A flag that controls whether coordinator mode is available might trigger a UI state update when it is enabled mid-session. Most flag changes take effect naturally at their next evaluation point — the next time the query engine checks `feature('extended_thinking_enabled')`, it sees the updated value.

## Gating Tools with Feature Flags

Tool registration is the natural place to apply tool-level flags. Tools that are behind a rollout flag are only added to the tool registry when the flag is on:

```typescript
export function buildToolRegistry(appState: AppState): Tool[] {
  const tools: Tool[] = [
    FileReadTool,
    FileEditTool,
    BashTool,
    GlobTool,
    GrepTool,
  ]

  if (feature('web_fetch_enabled')) {
    tools.push(WebFetchTool)
  }

  if (feature('web_search_enabled')) {
    tools.push(WebSearchTool)
  }

  if (feature('lsp_hover_enabled') && appState.lspClient !== null) {
    tools.push(LspHoverTool)
  }

  if (feature('agent_tool_enabled')) {
    tools.push(AgentTool)
  }

  return tools
}
```

A tool that is not in the registry is never sent to the API as a tool definition, which means the model never tries to call it. This is cleaner than registering all tools and then rejecting calls to disabled ones — the model cannot call what it does not know exists.

## Build-Time Dead Code Elimination

Runtime flags leave all the code in the bundle, even code for features that are permanently disabled in a given build. Bun's bundler provides a mechanism to eliminate this code at build time through a `feature()` function that is evaluated during bundling:

```typescript
// This import is replaced by the bundler
import { feature } from 'bun:bundle'

if (feature('COORDINATOR_MODE')) {
  // This entire block is removed from the bundle when the flag is off
  registerCoordinatorModeHandlers()
}
```

`bun:bundle` is a special Bun import that is only available during the bundling phase. `feature()` from this module is evaluated at build time, not at runtime. The bundler replaces `feature('COORDINATOR_MODE')` with `true` or `false` based on the build configuration, and then dead code elimination removes branches that are statically false:

```typescript
// Build configuration in build.ts
await Bun.build({
  entrypoints: ['src/main.ts'],
  outdir: 'dist',
  define: {
    'feature("COORDINATOR_MODE")': 'true',
    'feature("LEGACY_PERMISSION_UI")': 'false',
  },
})
```

After bundling, `feature('LEGACY_PERMISSION_UI')` is replaced with `false` everywhere, and the tree-shaker removes all code inside `if (feature('LEGACY_PERMISSION_UI')) { ... }` blocks. Code that was conditionally included for a deprecated feature path vanishes from the production bundle entirely.

Build-time and runtime flags serve different purposes. Build-time elimination is for features that are permanently on or off for a given build target — coordinator mode ships in the full binary but is excluded from a stripped-down embedding. Runtime evaluation is for features that need to vary per user or be changed without a redeploy.

The same `feature()` function name is used for both, but they are different imports. Code that imports from `bun:bundle` is only valid during bundling; code that imports from `src/flags.ts` is runtime. They coexist in the codebase with no naming conflict because they serve different call sites.

## Testing with Flags

Tests that cover flagged code need to control flag state. The `withFlags` helper overrides the global flag client for the duration of a test:

```typescript
export function withFlags(
  overrides: Record<string, unknown>,
  fn: () => Promise<void> | void,
): Promise<void> {
  const original = globalClient

  const mockClient = {
    isOn: (name: string) => {
      const value = overrides[name]
      return value === true || value === 1 || value === '1'
    },
    getFeatureValue: <T>(name: string, fallback: T): T => {
      return (name in overrides ? overrides[name] : fallback) as T
    },
    setFeatures: () => {},
  } as unknown as GrowthBook

  globalClient = mockClient

  const cleanup = () => { globalClient = original }

  const result = fn()
  if (result instanceof Promise) {
    return result.finally(cleanup)
  }
  cleanup()
  return Promise.resolve()
}
```

Test usage is straightforward:

```typescript
test('extended thinking is used when flag is on', async () => {
  await withFlags({ extended_thinking_enabled: true }, async () => {
    const params = buildApiParams(testMessage, testAppState)
    expect(params.thinking).toEqual({ type: 'enabled', budget_tokens: 10_000 })
  })
})

test('extended thinking is skipped when flag is off', async () => {
  await withFlags({ extended_thinking_enabled: false }, async () => {
    const params = buildApiParams(testMessage, testAppState)
    expect(params.thinking).toBeUndefined()
  })
})
```

`withFlags` restores the original client in a `finally` block, so test isolation is guaranteed even if the test throws. Tests do not need to tear down flag state manually.

## The Full Initialization Sequence

At session startup, flag initialization runs after settings load and before the query engine starts:

```typescript
export async function initializeSession(options: SessionOptions): Promise<AppState> {
  // 1. Load settings
  const { settings } = await loadConfig({ cwd: options.cwd, cliFlags: options.flags })

  // 2. Determine user identity for flag evaluation
  const userId = await getOrCreateUserId()

  // 3. Load features
  let featuresJson: FeaturesJSON = {}
  if (settings.growthbook?.clientKey) {
    featuresJson = await loadFeaturesFromApi({
      apiHost: settings.growthbook.apiHost ?? 'https://cdn.growthbook.io',
      clientKey: settings.growthbook.clientKey,
      cacheFile: path.join(os.homedir(), '.claude', 'features-cache.json'),
    })
  } else {
    // Local features file
    try {
      const raw = await fs.readFile(
        path.join(os.homedir(), '.claude', 'features.json'),
        'utf-8',
      )
      featuresJson = JSON.parse(raw)
    } catch {
      // No local features file — all flags use their default values
    }
  }

  // 4. Initialize flag client with session context
  const flagClient = createFlagClient({
    featuresJson,
    userId,
    attributes: {
      platform: process.platform,
      env: process.env.NODE_ENV ?? 'production',
      version: APP_VERSION,
      isInteractive: options.isInteractive,
      betaUser: settings.betaFeatures ?? false,
    },
  })
  initFlags(flagClient)

  // 5. Start background polling if connected
  if (settings.growthbook?.clientKey) {
    const stopPolling = startFlagPolling({
      apiHost: settings.growthbook.apiHost ?? 'https://cdn.growthbook.io',
      clientKey: settings.growthbook.clientKey,
      cacheFile: path.join(os.homedir(), '.claude', 'features-cache.json'),
    })
    registerCleanup(stopPolling)
  }

  // ... rest of session initialization
}
```

`getOrCreateUserId` reads or creates a stable UUID in `~/.claude/user-id`. The same UUID persists across sessions so that experiment assignments are consistent — the same user always lands in the same A/B group across restarts. The UUID has no connection to the user's Anthropic account; it is an anonymous local identifier used only for consistent hashing.

After this initialization, every `feature()` call in the codebase evaluates against the loaded features file, the session attributes, and any environment variable overrides. New features ship gated, roll out incrementally, and can be killed in seconds.
