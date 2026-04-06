# Chapter 28: Configuration Management

Every setting the assistant exposes — which model to use, which tools to enable, which paths are allowed, how permissions work — lives somewhere. In the simplest design, it all lives in a single JSON file. The real design is more complex: a user has global preferences, a project has its own requirements, a CI environment passes flags on the command line, and an enterprise IT department wants to lock certain values permanently. These sources conflict, they span directories, and they change during a session. Configuration management is the layer that reconciles all of them into a single coherent view of what the assistant should do.

The system is built around three components: a Zod schema that defines the shape of every valid setting, a migration runner that upgrades older settings files to the current schema version, and a merge pipeline that evaluates all configuration sources in precedence order and produces one final resolved settings object. Environment variable overrides, MDM policy locks, and live reload sit on top of this foundation.

## The Settings Schema

The top-level settings type captures everything the assistant can be configured to do:

```typescript
export const SettingsSchema = z.object({
  version: z.number().int().min(1).default(1),
  model: z.string().optional(),
  smallModel: z.string().optional(),
  largeModel: z.string().optional(),
  maxTokens: z.number().int().positive().optional(),
  temperature: z.number().min(0).max(1).optional(),
  tools: z.object({
    enabled: z.array(z.string()).optional(),
    disabled: z.array(z.string()).optional(),
  }).optional(),
  permissions: z.object({
    allow: z.array(z.string()).optional(),
    deny: z.array(z.string()).optional(),
    defaultMode: PermissionModeSchema.optional(),
    additionalDirectories: z.array(z.string()).optional(),
  }).optional(),
  hooks: z.record(z.string(), z.array(HookMatcherSchema)).optional(),
  mcpServers: z.record(z.string(), McpServerConfigSchema).optional(),
  env: z.record(z.string(), z.string()).optional(),
  apiKeyHelper: z.string().optional(),
  includeCoAuthoredBy: z.boolean().optional(),
  cleanupPeriodDays: z.number().int().nonneg().optional(),
  autoUpdaterStatus: AutoUpdaterStatusSchema.optional(),
  preferredNotifChannel: z.string().optional(),
}).strict()

export type Settings = z.infer<typeof SettingsSchema>
```

The `.strict()` call at the end is deliberate. A settings file that contains an unrecognized key — say, `moodel` instead of `model` — fails validation immediately rather than silently ignoring the typo. This is user-hostile in one direction (parse errors on unknown fields) but user-friendly in another (typos are caught before they silently have no effect). The tradeoff is correct: failing loudly on an unknown field is far better than letting `moodel: "claude-opus-4-6"` sit in the config for months with no effect.

The `version` field drives the migration system. Every settings file written by the current version of the assistant has a version stamp. A settings file written by an older version may lack fields added since, or may have fields in a format the current schema no longer accepts. The version field lets the migration runner identify how much work it needs to do before the file can be parsed.

## Reading Settings Files

Settings files live at fixed paths. User-level settings go in `~/.claude/settings.json`. Project-level settings go in `.claude/settings.json` at the working directory root, with a second file `.claude/settings.local.json` for local overrides the user does not want to commit to source control. Enterprise policy lives at a platform-specific path that varies by OS and MDM vendor.

`readSettingsFile` handles a single file. It reads the file, parses the JSON, runs the migration pipeline if the `version` field is stale, then validates against `SettingsSchema`:

```typescript
export async function readSettingsFile(
  filePath: string,
): Promise<{ data: Settings | null; error: string | null }> {
  let raw: string
  try {
    raw = await fs.readFile(filePath, 'utf-8')
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code === 'ENOENT') {
      return { data: null, error: null }
    }
    return { data: null, error: `Cannot read ${filePath}: ${(err as Error).message}` }
  }

  let parsed: unknown
  try {
    parsed = JSON.parse(raw)
  } catch {
    return { data: null, error: `${filePath} is not valid JSON` }
  }

  const migrated = await migrateSettings(parsed)
  const result = SettingsSchema.safeParse(migrated)
  if (!result.success) {
    const issues = result.error.issues
      .map(i => `  ${i.path.join('.')}: ${i.message}`)
      .join('\n')
    return { data: null, error: `${filePath} has invalid settings:\n${issues}` }
  }

  return { data: result.data, error: null }
}
```

A missing file is not an error — it returns `null` data with no error, and the merge pipeline treats `null` as an empty settings object. A malformed JSON file is an error. A JSON file that passes parse but fails schema validation is also an error, and the error message includes every failing field with a human-readable description of the problem. Users who typo a key see the failing field name and the schema's expectation, not an opaque validation failure.

## Migration Runners

Every settings file carries a version number. `migrateSettings` is a chain of discrete transformations keyed by version. Each migration takes the previous version's raw object (typed as `unknown`) and returns the next version's raw object:

```typescript
const migrations: Record<number, (settings: unknown) => unknown> = {
  1: migrateV1toV2,
  2: migrateV2toV3,
}

export async function migrateSettings(raw: unknown): Promise<unknown> {
  if (typeof raw !== 'object' || raw === null) return raw

  const obj = raw as Record<string, unknown>
  let current = obj
  let version = typeof obj.version === 'number' ? obj.version : 1

  while (version in migrations) {
    current = migrations[version]!(current) as Record<string, unknown>
    version++
  }

  return current
}
```

Each migration function receives the pre-migration object as `unknown` and produces the post-migration object. The function is responsible for reading any fields it wants to transform and writing their new representations. A migration that renames a field copies the value from the old key to the new key and deletes the old one. A migration that splits one field into two reads the single field and writes both halves. A migration that removes a field that no longer exists just deletes it.

The concrete first migration looks like this:

```typescript
function migrateV1toV2(raw: unknown): unknown {
  if (typeof raw !== 'object' || raw === null) return raw
  const obj = { ...(raw as Record<string, unknown>) }

  // v1 had a single `allowedTools` array; v2 splits into `tools.enabled`
  if (Array.isArray(obj.allowedTools)) {
    obj.tools = { enabled: obj.allowedTools }
    delete obj.allowedTools
  }

  // v1 stored `defaultPermissionMode` at the top level; v2 nests it
  if (typeof obj.defaultPermissionMode === 'string') {
    obj.permissions = {
      ...(typeof obj.permissions === 'object' ? obj.permissions as object : {}),
      defaultMode: obj.defaultPermissionMode,
    }
    delete obj.defaultPermissionMode
  }

  obj.version = 2
  return obj
}
```

Migrations never run the Zod schema — they operate on raw JSON objects, because the schema they would validate against is the *current* schema, not the schema at the time the file was written. Running schema validation before migration would reject every file that predates the current schema. The Zod parse happens exactly once, after all migrations complete.

When a migration runs on a user's settings file, the assistant can optionally write the migrated content back to disk. This prevents re-running migrations on every startup. The write is guarded: if the file is in a read-only location (such as an enterprise policy directory), the migration result is used in memory but not written back.

## The Merge Pipeline

Four sources contribute settings: the enterprise policy layer, the user-level settings file, the project-level settings file, and the project-local settings file. Command-line flags and environment variables add a fifth source that sits above all file-based configuration. The merge pipeline collapses these into one final `Settings` object.

Merge precedence from lowest to highest:

| Source | Path | Who controls it |
|--------|------|-----------------|
| Defaults | Built into schema `.default()` | The assistant itself |
| User global | `~/.claude/settings.json` | The individual user |
| Project | `.claude/settings.json` | The project (committed) |
| Project local | `.claude/settings.local.json` | The user's machine (git-ignored) |
| CLI flags | `--model`, `--verbose`, etc. | The command being run |
| Env variables | `ANTHROPIC_MODEL`, etc. | The shell environment |
| Enterprise policy | Platform-specific | The IT administrator |

Enterprise policy is the exception to the normal precedence order. Most settings follow the principle that more-specific sources win: project settings override user settings, local settings override project settings. Policy is different — it enforces a floor (minimum restrictions) and a ceiling (maximum capabilities) that override even environment variables and flags. A policy that disables web fetching cannot be circumvented by setting an environment variable.

`mergeSettings` implements the cascade. For simple scalar fields (model name, temperature, max tokens), it picks the last non-undefined value in precedence order. For array fields (allowed paths, disabled tools), it concatenates the arrays from all sources and deduplicates. For the hooks and mcpServers record fields, it deep-merges: a project that defines an additional MCP server does not lose the user's globally configured servers.

```typescript
export function mergeSettings(
  ...layers: Array<Partial<Settings> | null | undefined>
): Settings {
  const nonNull = layers.filter((l): l is Partial<Settings> => l != null)
  
  let result: Partial<Settings> = {}

  for (const layer of nonNull) {
    // Scalars: last defined wins
    for (const key of SCALAR_KEYS) {
      if (layer[key] !== undefined) {
        (result as Record<string, unknown>)[key] = layer[key]
      }
    }

    // Arrays: concatenate and deduplicate
    for (const key of ARRAY_KEYS) {
      const existing = (result as Record<string, unknown>)[key] as unknown[] | undefined
      const incoming = (layer as Record<string, unknown>)[key] as unknown[] | undefined
      if (incoming !== undefined) {
        const combined = [...(existing ?? []), ...incoming]
        ;(result as Record<string, unknown>)[key] = [...new Set(combined)]
      }
    }

    // Records: shallow merge at the top level of each record
    for (const key of RECORD_KEYS) {
      const existing = (result as Record<string, unknown>)[key] as Record<string, unknown> | undefined
      const incoming = (layer as Record<string, unknown>)[key] as Record<string, unknown> | undefined
      if (incoming !== undefined) {
        ;(result as Record<string, unknown>)[key] = { ...(existing ?? {}), ...incoming }
      }
    }
  }

  return SettingsSchema.parse(result)
}
```

The final `SettingsSchema.parse(result)` at the end of the merge is intentional. Merging partial objects from multiple sources can produce a result that satisfies the individual source schemas but violates a cross-field constraint in the final schema. Parsing the merged result catches these: a user-level settings file might be individually valid, and a project-level file might be individually valid, but together they might produce an illegal combination that the schema rejects.

## Enterprise Policy and MDM Locks

Enterprise deployments use Mobile Device Management (MDM) to push settings that employees cannot override. The MDM layer reads from a platform-specific path:

| Platform | Policy file path |
|----------|-----------------|
| macOS | `/Library/Preferences/com.anthropic.claude-code.plist` (plist or JSON) |
| Windows | `HKEY_LOCAL_MACHINE\Software\Anthropic\ClaudeCode\policy.json` |
| Linux | `/etc/claude-code/policy.json` |

Policy files use the same `Settings` schema as user settings files but with an additional wrapper that distinguishes locked values from default values:

```typescript
export const PolicySchema = z.object({
  locked: SettingsSchema.partial().optional(),
  defaults: SettingsSchema.partial().optional(),
})

export type Policy = z.infer<typeof PolicySchema>
```

`locked` values override everything — they sit above CLI flags and environment variables in the precedence stack. `defaults` values sit below user settings — they provide organization-wide defaults that users can override. This two-tier structure lets IT administrators both enforce floors ("no web access") and set reasonable defaults ("use this approved model") without locking employees into a rigid configuration they cannot personalize.

`applyPolicy` runs after the full merge completes:

```typescript
export function applyPolicy(merged: Settings, policy: Policy): Settings {
  const withDefaults = policy.defaults
    ? mergeSettings(policy.defaults, merged)
    : merged

  if (!policy.locked) return withDefaults

  // Locked values forcibly overwrite the merged result
  return SettingsSchema.parse({
    ...withDefaults,
    ...policy.locked,
    // For record types, merge locked fields into (not over) the full record
    ...(policy.locked.hooks && {
      hooks: { ...(withDefaults.hooks ?? {}), ...policy.locked.hooks },
    }),
    ...(policy.locked.mcpServers && {
      mcpServers: { ...(withDefaults.mcpServers ?? {}), ...policy.locked.mcpServers },
    }),
  })
}
```

The hooks and mcpServers record merges preserve the user's entries rather than discarding them. An IT administrator that locks one MCP server into the configuration does not remove the user's personal servers — the administrator's entry is added to the record. For scalar values like `model` or `permissions.defaultMode`, a locked value completely replaces the merged value, which is the intended behavior.

## Environment Variable Overrides

Environment variables provide the fifth source in the merge pipeline. They are parsed after file-based settings and before enterprise policy. The mapping between environment variables and settings keys is explicit and enumerated:

```typescript
const ENV_MAPPINGS: Array<{
  env: string
  key: keyof Settings
  parse: (value: string) => unknown
}> = [
  {
    env: 'ANTHROPIC_MODEL',
    key: 'model',
    parse: (v) => v,
  },
  {
    env: 'CLAUDE_MAX_TOKENS',
    key: 'maxTokens',
    parse: (v) => {
      const n = parseInt(v, 10)
      if (isNaN(n) || n <= 0) throw new Error(`CLAUDE_MAX_TOKENS must be a positive integer, got: ${v}`)
      return n
    },
  },
  {
    env: 'CLAUDE_TEMPERATURE',
    key: 'temperature',
    parse: (v) => {
      const n = parseFloat(v)
      if (isNaN(n) || n < 0 || n > 1) throw new Error(`CLAUDE_TEMPERATURE must be between 0 and 1, got: ${v}`)
      return n
    },
  },
]

export function readEnvSettings(): Partial<Settings> {
  const result: Partial<Settings> = {}
  for (const { env, key, parse } of ENV_MAPPINGS) {
    const value = process.env[env]
    if (value !== undefined) {
      try {
        ;(result as Record<string, unknown>)[key] = parse(value)
      } catch (err) {
        throw new ConfigError(`Environment variable ${env}: ${(err as Error).message}`)
      }
    }
  }
  return result
}
```

The explicit mapping list means that environment variables are documented — every variable that affects configuration exists in the source as an explicit entry, not as a dynamic reflection of settings keys. This makes the set of valid variables finite and auditable. A variable name typo fails silently (the variable is unknown, so it has no effect), but the mapping list documents all supported variables so the user can check.

`ConfigError` is a typed error class that the startup sequence catches and formats for the user. A bad environment variable value terminates startup with a clear message rather than propagating a generic parse error deep into the tool dispatch logic.

## The Config Loader

`loadConfig` is the entry point that the session startup calls. It runs every read and merge in order and returns the final resolved settings plus a list of any non-fatal warnings (deprecated keys, unknown fields in policy files):

```typescript
export async function loadConfig(options: {
  cwd: string
  cliFlags: Partial<Settings>
}): Promise<{ settings: Settings; warnings: string[] }> {
  const warnings: string[] = []

  const [userResult, projectResult, localResult, policy] = await Promise.all([
    readSettingsFile(getUserSettingsPath()),
    readSettingsFile(getProjectSettingsPath(options.cwd)),
    readSettingsFile(getProjectLocalSettingsPath(options.cwd)),
    readPolicyFile(),
  ])

  for (const result of [userResult, projectResult, localResult]) {
    if (result.error) warnings.push(result.error)
  }

  const envSettings = readEnvSettings()

  const merged = mergeSettings(
    userResult.data,
    projectResult.data,
    localResult.data,
    envSettings,
    options.cliFlags,
  )

  const withPolicy = policy ? applyPolicy(merged, policy) : merged

  return { settings: withPolicy, warnings }
}
```

All four file reads run in parallel with `Promise.all`. File read errors do not abort the load — a settings file with a parse error contributes nothing to the merge (its `data` is null) but adds its error message to `warnings`. The caller renders warnings to the user at startup. A user who has a typo in their settings file sees the specific field that failed; the assistant starts with partial configuration rather than refusing to start.

`getProjectSettingsPath` walks up the directory tree from `cwd` until it finds a `.claude/` directory or reaches the filesystem root. This means a project's settings file is found regardless of which subdirectory the user launched the assistant from — the same convention git uses to find `.git/`.

## Dynamic Config Reloading

Settings files can change during a session. A user might edit `.claude/settings.json` to add a new tool permission, or a build script might update `settings.local.json` with project-specific environment variables. The assistant can detect these changes and reload without restarting.

`watchConfigFiles` uses `fs.watch` to register listeners on each settings file path. When a change event fires, it schedules a reload after a short debounce window (100ms) to avoid reloading on every write during a rapid edit:

```typescript
export function watchConfigFiles(
  paths: string[],
  onReload: (newSettings: Settings) => void,
): () => void {
  const watchers: fs.FSWatcher[] = []
  let debounceTimer: ReturnType<typeof setTimeout> | null = null

  for (const filePath of paths) {
    try {
      const watcher = fs.watch(filePath, { persistent: false }, (event) => {
        if (event !== 'change' && event !== 'rename') return
        if (debounceTimer) clearTimeout(debounceTimer)
        debounceTimer = setTimeout(async () => {
          try {
            const { settings } = await loadConfig({ cwd: process.cwd(), cliFlags: {} })
            onReload(settings)
          } catch {
            // Reload errors are logged but don't crash the session
          }
        }, 100)
      })
      watchers.push(watcher)
    } catch {
      // Watching a file that doesn't exist yet is not an error
    }
  }

  return () => {
    if (debounceTimer) clearTimeout(debounceTimer)
    watchers.forEach(w => w.close())
  }
}
```

The `onReload` callback receives the full newly-resolved settings object. The caller updates `appState` through the same functional update path as any other state change — `setAppState(prev => ({ ...prev, settings: newSettings }))`. Because `appState` updates are applied atomically, in-flight tool calls see a consistent settings snapshot for their entire duration: a tool that reads `appState.settings.permissions` at the start of a file write will not see different permissions partway through even if a reload happens concurrently.

Not all settings are live-reloadable. The `model` field, for example, is read when the `QueryEngine` initializes; changing it requires a new session. The reload callback updates the in-memory state, and next-turn behavior picks up the new value for settings that are read per-turn. Settings that are read once at startup (like `mcpServers`, since the MCP client connections are opened at startup) are noted in documentation but do not take effect until restart.

## Writing Settings

The assistant writes settings files in two situations: when a migration upgrades an older file, and when the user changes a setting through a UI action or the `/config` command. Both use the same `writeSettingsFile` function:

```typescript
export async function writeSettingsFile(
  filePath: string,
  settings: Partial<Settings>,
): Promise<{ error: string | null }> {
  const validated = SettingsSchema.partial().safeParse(settings)
  if (!validated.success) {
    return { error: `Invalid settings: ${validated.error.message}` }
  }

  const existing = await readSettingsFile(filePath)
  const merged = { ...(existing.data ?? {}), ...validated.data }

  try {
    await fs.mkdir(path.dirname(filePath), { recursive: true })
    await fs.writeFile(
      filePath,
      JSON.stringify({ ...merged, version: CURRENT_SETTINGS_VERSION }, null, 2),
      'utf-8',
    )
    return { error: null }
  } catch (err) {
    return { error: `Cannot write ${filePath}: ${(err as Error).message}` }
  }
}
```

Write operations merge the new values into the existing file rather than replacing it. A user who sets `model` through the `/config set model claude-opus-4-6` command ends up with a settings file that contains only the fields that were already there plus the updated model — the command does not overwrite unrelated settings. The `version` field is stamped to `CURRENT_SETTINGS_VERSION` on every write so that the file will not trigger migrations on the next startup.

The write creates the parent directory if it does not exist. On first run, `~/.claude/` may not exist; `mkdir({ recursive: true })` handles this without a separate existence check.

## The `/config` Command

The user-facing interface to the settings system is the `/config` slash command. It has three subcommands:

```
/config list              — print all resolved settings and their sources
/config get <key>         — print one setting's value and where it came from
/config set <key> <value> — write a value to the project-local settings file
```

`/config list` shows the merged result alongside source attribution — which layer each value came from:

```
model              claude-sonnet-4-6    [project: .claude/settings.json]
maxTokens          8192                 [user: ~/.claude/settings.json]
permissions.allow  src/**               [project-local: .claude/settings.local.json]
                   tests/**             [project: .claude/settings.json]
temperature        (default)
```

Source attribution is implemented by running the merge pipeline in trace mode: instead of returning the final merged value, the pipeline records the layer that contributed each field. The trace is stored alongside the `Settings` object in the config loader's return value and rendered by `/config list`.

`/config set` writes exclusively to the project-local settings file. It does not write to the user global or committed project settings. This is a deliberate default: settings changes made interactively are local by definition. A user who wants a change committed to the project's `.claude/settings.json` can either edit that file directly or use `--global` to route the write to `~/.claude/settings.json`.

Policy-locked values are read-only. `writeSettingsFile` checks whether the key being written is locked by enterprise policy before writing; if it is, the write fails with a message that explains the restriction and identifies the source of the lock.

## Putting It Together

The `src/config/` directory the chapter builds contains four files:

- `schema.ts` — the Zod schema, type exports, and the list of scalar/array/record keys used in merge
- `migrations.ts` — the migration chain indexed by version number
- `loader.ts` — `readSettingsFile`, `mergeSettings`, `applyPolicy`, `loadConfig`, `writeSettingsFile`
- `watcher.ts` — `watchConfigFiles` and the debounce logic

The session startup in `main.ts` calls `loadConfig`, surfaces any warnings to the user, stores the result in `appState`, and calls `watchConfigFiles` with a callback that updates `appState.settings`. Every tool and every permission check reads from `appState.settings`, so the entire assistant operates on one consistent settings view at any point in time.

The `/config` command reads the same settings object and the source-attributed trace, rendering the merged state in a format a user can actually reason about. Because settings are validated at read time and again at write time, a user who edits a settings file manually and introduces a typo sees a clear error at startup rather than silent misconfiguration.

The architecture separates concerns cleanly: the schema defines what is valid, the migrations define how to reach validity from older formats, the merge pipeline defines how multiple sources combine, and the loader composes all three. Adding a new setting means touching `schema.ts` — add the field, add it to the appropriate `SCALAR_KEYS` / `ARRAY_KEYS` / `RECORD_KEYS` list in `loader.ts`, and optionally add an environment variable mapping. Everything else — merging, writing, live reload, attribution — works without modification.

---

*End of chapter:* users configure the assistant via `.assistant/settings.json` without changing code, settings are validated on read, migrated from older formats, merged across user and project layers in explicit precedence order, and locked values enforced by enterprise policy cannot be overridden even by environment variables or flags.
