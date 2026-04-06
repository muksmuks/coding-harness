# Chapter 21: Plugin Architecture

The core tools and commands built in previous chapters cover the fundamentals: read files, edit files, run shell commands, search code. But a coding assistant that can only do what its authors anticipated is a closed system. The plugin architecture opens that system — anyone can add slash commands, custom tools, hooks that intercept behavior, and MCP server configurations, all without touching the assistant's core code and without requiring a new release.

The plugin system has two tiers. First-party plugins ship with the assistant and can be enabled or disabled by the user. Third-party plugins are installed from external sources — GitHub repositories, npm packages, or git URLs — and discovered through a marketplace index. Both tiers use the same loading mechanism, manifest format, and component types.

## Plugin Directory Structure

A plugin is a directory with a conventional layout. The loader looks for specific subdirectories and files, and each one that exists contributes capabilities to the assistant:

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # Manifest: name, version, description, author
├── commands/              # Custom slash commands (Markdown files)
│   ├── word-count.md      # Becomes /plugin:word-count
│   └── summarize.md       # Becomes /plugin:summarize
├── agents/                # Custom agent definitions (Markdown files)
│   └── reviewer.md        # Code review agent
├── skills/                # Skill directories (see Chapter 22)
├── hooks/
│   └── hooks.json         # Lifecycle hooks
└── output-styles/         # Custom output renderers
```

Each component directory is optional. A plugin with only a `commands/` directory and no manifest is a valid plugin — it gets a synthetic manifest with a name derived from the directory name. The loader is tolerant of missing components, collecting errors for any referenced paths that don't exist rather than failing immediately.

## The Manifest

`plugin.json` inside `.claude-plugin/` describes the plugin to the loader and to the user:

```json
{
  "name": "word-count",
  "version": "1.0.0",
  "description": "Adds a /word-count command and a pre-tool hook for counting tokens",
  "author": {
    "name": "Jane Developer",
    "email": "jane@example.com",
    "url": "https://github.com/jane"
  },
  "keywords": ["writing", "statistics"],
  "hooks": "./custom-hooks.json",
  "commands": {
    "word-count": { "source": "./commands/word-count.md", "description": "Count words in a file" }
  }
}
```

The `PluginManifestSchema` validates this at load time:

```typescript
const PluginManifestMetadataSchema = lazySchema(() =>
  z.object({
    name: z.string().min(1)
      .refine(name => !name.includes(' '), {
        message: 'Plugin name cannot contain spaces. Use kebab-case.'
      })
      .describe('Unique identifier, prefer kebab-case'),
    version: z.string().optional(),
    description: z.string().optional(),
    author: PluginAuthorSchema().optional(),
    homepage: z.string().url().optional(),
    keywords: z.array(z.string()).optional(),
    dependencies: z.array(DependencyRefSchema()).optional(),
  })
)
```

The `commands` field in the manifest supports three formats. A single relative path `"./commands/word-count.md"` adds one command. An array of paths adds several. And an object mapping — `{ "word-count": { "source": "./...", "description": "..." } }` — lets the manifest provide rich metadata like a description override and the tools to allow when the command runs, which the commands directory alone cannot express.

The path format uses relative paths starting with `./` — the schema enforces this with `.startsWith('./')`. Absolute paths are rejected to prevent plugins from referencing files outside their own directory tree.

## Loading a Plugin from a Path

`createPluginFromPath` is the function that turns a directory on disk into a `LoadedPlugin` object. It runs in five steps:

First, it reads the manifest from `.claude-plugin/plugin.json`. If that file doesn't exist, it falls back to `plugin.json` at the root (legacy location). If neither exists, it creates a synthetic manifest using the directory name as the plugin name.

Second, it probes for the conventional component directories in parallel — `commands/`, `agents/`, `skills/`, `output-styles/` — and sets the corresponding path fields on the plugin object:

```typescript
const [commandsDirExists, agentsDirExists, skillsDirExists, outputStylesDirExists] =
  await Promise.all([
    !manifest.commands ? pathExists(join(pluginPath, 'commands')) : false,
    !manifest.agents  ? pathExists(join(pluginPath, 'agents'))   : false,
    !manifest.skills  ? pathExists(join(pluginPath, 'skills'))   : false,
    !manifest.outputStyles ? pathExists(join(pluginPath, 'output-styles')) : false,
  ])

if (commandsDirExists) plugin.commandsPath = join(pluginPath, 'commands')
```

The `!manifest.commands` short-circuit prevents double-loading: if the manifest already declares explicit command paths, the conventional `commands/` directory is not also added.

Third, it processes manifest-declared component paths. For each path listed in `manifest.commands`, `manifest.agents`, or `manifest.skills`, it checks the path exists, collects a `path-not-found` error if not, and adds valid paths to the `commandsPaths` / `agentsPaths` / `skillsPaths` arrays on the plugin.

Fourth, it loads the hooks configuration if `hooks/hooks.json` exists. The hooks file has its own schema:

```typescript
const PluginHooksSchema = lazySchema(() =>
  z.object({
    description: z.string().optional(),
    hooks: z.lazy(() => HooksSchema()),
  })
)
```

The `z.lazy` wrapper allows the hooks schema to reference itself for nested hook definitions without a circular import.

Fifth, it extracts any MCP server configurations and LSP server configurations from the manifest, validating each against `McpServerConfigSchema`. Invalid server configs produce `mcp-config-invalid` errors rather than failing the whole plugin — a malformed MCP server entry shouldn't disable all the plugin's commands.

The assembled `LoadedPlugin` object carries everything the rest of the system needs:

```typescript
type LoadedPlugin = {
  name: string
  manifest: PluginManifest
  path: string
  source: string
  repository: string
  enabled?: boolean
  commandsPath?: string
  commandsPaths?: string[]
  commandsMetadata?: Record<string, CommandMetadata>
  agentsPath?: string
  skillsPath?: string
  hooksConfig?: HooksSettings
  mcpServers?: Record<string, McpServerConfig>
}
```

## Plugin Sources and Installation

Plugins come from four external sources, each handled by a different installation function:

**GitHub** (`source: 'github'`, `repo: 'owner/repo'`) clones via SSH for normal use or HTTPS for remote/cloud environments. The repo format `owner/repo` is validated against `/^[a-zA-Z0-9-_.]+\/[a-zA-Z0-9-_.]+$/` to prevent injection.

**Git URL** (`source: 'git'`, `url: '...'`) clones directly from a validated git URL. The URL goes through `validateGitUrl` which checks for `https://`, `http://`, `git@`, or `file://` schemes and rejects anything else.

**Git subdirectory** (`source: 'git-subdir'`) is the most sophisticated option: it uses partial clone with `--filter=tree:0` and sparse-checkout to download only the subdirectory that contains the plugin, not the entire repository. For large monorepos this can be the difference between downloading 2 MB and 200 MB.

**npm** (`source: 'npm'`, `package: '...'`) installs from the npm registry, optionally pinned to a version and a custom registry URL.

All installation paths write to a versioned cache directory under `~/.claude/plugins/cache/{marketplace}/{plugin}/{version}/`. The cache key includes the marketplace name, plugin name, and version, which allows multiple versions of the same plugin to coexist during upgrades. A symlink at the canonical path points to the current version.

Path traversal is prevented at the cache level: version strings are sanitized by replacing any character outside `[a-zA-Z0-9\-_.]` with a dash before they appear in directory names. The `validatePathWithinBase` function ensures no resolved plugin path escapes the cache directory.

## Plugin Load Results and Error Handling

`loadAllPlugins` — the function that runs at startup — returns a `PluginLoadResult`:

```typescript
type PluginLoadResult = {
  enabled: LoadedPlugin[]
  disabled: LoadedPlugin[]
  errors: PluginError[]
}
```

Individual plugin failures are collected rather than thrown. If the `word-count` plugin's commands directory is missing, the plugin still loads with that component absent. If the manifest is malformed JSON, the plugin fails entirely — but other plugins continue loading. The error goes into `errors` as a `PluginError` discriminated union:

```typescript
type PluginError =
  | { type: 'manifest-parse-error'; source: string; manifestPath: string; parseError: string }
  | { type: 'manifest-validation-error'; source: string; manifestPath: string; validationErrors: string[] }
  | { type: 'path-not-found'; source: string; plugin?: string; path: string; component: PluginComponent }
  | { type: 'mcp-config-invalid'; source: string; plugin: string; serverName: string; validationError: string }
  | { type: 'hook-load-failed'; source: string; plugin: string; hookPath: string; reason: string }
  | { type: 'generic-error'; source: string; plugin?: string; error: string }
  // ... more specific types
```

The `getPluginErrorMessage` function produces a human-readable string from any error variant, used in the `/plugins` UI. The discriminated union means the UI can also render different error types differently — a `git-auth-failed` error can include a prompt to check SSH keys; a `marketplace-blocked-by-policy` error can show the enterprise contact for requesting an exception.

## Hooks: Extending Behavior Without Forking

Hooks are the most powerful plugin capability. Instead of a plugin providing a new command or tool, it intercepts existing behavior: before a tool runs, after a tool runs, when a message is submitted, when the session starts.

The hooks configuration in `hooks/hooks.json` specifies shell commands or scripts to run at each event:

```json
{
  "description": "Token counting hooks",
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Running bash command: ' $CLAUDE_TOOL_INPUT_COMMAND"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "command",
            "command": "/usr/local/bin/log-tool-usage.sh"
          }
        ]
      }
    ]
  }
}
```

Hook events include `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop`, `SubagentStop`, and `Notification`. Each event receives context through environment variables: `CLAUDE_TOOL_INPUT_COMMAND` for bash tool calls, `CLAUDE_TOOL_NAME` for the tool being invoked, `CLAUDE_SESSION_ID` for the current session.

The `matcher` field is a regular expression matched against the tool name or event context. A `PreToolUse` hook with `matcher: "Bash"` fires only for bash tool calls. `matcher: ".*"` fires for all tools.

Hook commands can influence behavior through their exit code and stdout. A `PreToolUse` hook that exits with code 2 blocks the tool from running and surfaces the stdout as an error to the model. A hook that exits 0 allows the tool to proceed. This is how security policies are enforced at the hook level — a hook that checks whether a Bash command is in an approved list can block unapproved commands without requiring changes to the permission system.

The loader merges hook configurations from three sources: the conventional `hooks/hooks.json` file, any additional hooks files specified in `manifest.hooks`, and inline hook objects in the manifest. All three are combined into a single `HooksSettings` object on the `LoadedPlugin`:

```typescript
async function loadPluginHooks(hooksConfigPath: string, pluginName: string): Promise<HooksSettings> {
  const content = await readFile(hooksConfigPath, { encoding: 'utf-8' })
  const rawHooksConfig = JSON.parse(content)
  const validated = PluginHooksSchema().parse(rawHooksConfig)
  return validated.hooks as HooksSettings
}
```

## Command Namespacing

Each command a plugin contributes gets a namespaced name: `/plugin:command-name`. A `word-count.md` file in the `commands/` directory of the `word-count` plugin becomes `/word-count:word-count`. If a plugin named `writing-tools` has a `summarize.md`, it becomes `/writing-tools:summarize`.

The namespace prevents collisions between plugins. Two different plugins can both define a `review` command without conflict. Users invoke plugin commands with the full namespaced form, and tab-completion in the UI shows the namespace so the user knows which plugin each command came from.

Built-in commands — those shipped with the assistant — use the same mechanism but are marked `isBuiltin: true` and get their own namespacing rules. The `/commit` skill from Chapter 22 appears as `/commit` rather than `/builtin:commit` because built-ins skip the namespace prefix.

## Marketplace and Policy Controls

Third-party plugins are discovered through a marketplace: a JSON file at a known URL that lists available plugins with their source configurations, versions, and descriptions. Users install by name: `word-count@anthropic-marketplace` installs the `word-count` plugin from the `anthropic-marketplace` marketplace.

Marketplace names are validated against an impersonation blocklist. The pattern `/(?:official[^a-z0-9]*(anthropic|claude)|(?:anthropic|claude)[^a-z0-9]*official|^(?:anthropic|claude)[^a-z0-9]*(marketplace|plugins|official))/i` blocks names like `claude-official-plugins` or `anthropic-marketplace-v2` that might deceive users into trusting an unofficial source. A separate allowlist of exact reserved names (`claude-code-marketplace`, `anthropic-plugins`, etc.) ensures official marketplaces can use their canonical names.

Enterprise deployments can restrict which marketplaces are permitted through policy settings. The `strictKnownMarketplaces` policy lists allowed marketplace names; plugins from any other marketplace are rejected with a `marketplace-blocked-by-policy` error. The `blockedMarketplaces` policy explicitly disallows specific names. These controls sit above the plugin loader — marketplace validation runs before `createPluginFromPath` is called, so a blocked marketplace never produces a half-loaded plugin.

## Built-in Plugins

First-party plugins ship with the assistant as `BuiltinPluginDefinition` objects defined in code rather than on disk:

```typescript
type BuiltinPluginDefinition = {
  name: string
  description: string
  version?: string
  skills?: BundledSkillDefinition[]
  hooks?: HooksSettings
  mcpServers?: Record<string, McpServerConfig>
  isAvailable?: () => boolean
  defaultEnabled?: boolean
}
```

The `isAvailable` callback allows platform-specific plugins. A built-in that requires macOS APIs can return `false` on Linux, causing the plugin to be hidden entirely from the `/plugins` UI rather than appearing as a disabled option. A Slack integration built-in only appears if the user has configured their Slack workspace.

Built-ins participate in the same enable/disable state management as external plugins. The user's preference is stored in settings as a boolean per plugin name. `defaultEnabled` sets the initial state before the user has expressed a preference — most built-ins default to enabled, but a built-in that requires additional setup might default to disabled.

## Putting It Together at Startup

Plugin loading happens during the startup sequence, before the first API request:

```typescript
async function loadAllPlugins(): Promise<PluginLoadResult> {
  const enabled: LoadedPlugin[] = []
  const disabled: LoadedPlugin[] = []
  const errors: PluginError[] = []

  // Load built-in plugins first
  for (const def of getBuiltinPlugins()) {
    if (def.isAvailable?.() === false) continue
    const plugin = builtinToLoadedPlugin(def)
    if (isPluginEnabled(plugin.name)) {
      enabled.push(plugin)
    } else {
      disabled.push(plugin)
    }
  }

  // Load installed plugins from the cache
  for (const pluginId of getInstalledPluginIds()) {
    const path = await resolvePluginPath(pluginId)
    if (!path) {
      errors.push({ type: 'plugin-cache-miss', source: pluginId, ... })
      continue
    }

    const { plugin, errors: loadErrors } = await createPluginFromPath(
      path,
      pluginId,
      isPluginEnabled(pluginId),
      pluginId,
    )
    errors.push(...loadErrors)

    if (plugin.enabled) {
      enabled.push(plugin)
    } else {
      disabled.push(plugin)
    }
  }

  return { enabled, disabled, errors }
}
```

The result feeds into the rest of the system. Enabled plugins' `commandsPath` values are passed to the command loader (Chapter 22). Their `hooksConfig` values are merged into the active hook registry. Their `mcpServers` are added to the MCP connection batch from Chapter 20. The separation between loading (which runs at startup) and registration (which connects each component to the part of the system that uses it) keeps the plugin loader itself small and testable.

A plugin that fails to load loses its commands and hooks from the active configuration, but the failure is surfaced to the user through the `/plugins` status command — which shows enabled plugins, disabled plugins, and any errors — rather than silently disappearing. For development, the `--plugin-dir` CLI flag loads a plugin from a local directory without going through the cache, which makes iteration quick: edit the plugin files, restart the assistant, see the changes.
