# Chapter 34: Packaging and Distribution

The assistant works on your machine. The goal of this chapter is to make it work on every machine — installed with a single command, running correctly on macOS, Linux, and Windows, versioned so that updates can be released without breaking existing users.

npm is the distribution channel. The package registry handles discoverability, versioning, and installation. `npm install -g my-assistant` downloads the package, puts its binary on the user's PATH, and leaves them with a working command. The package itself needs to contain the right files, declare its binary entry point, and handle the platform differences that appear when a user's shell is not the one you tested on.

## The Build Output

The source code is TypeScript with Bun-specific APIs scattered throughout: `Bun.file`, `Bun.spawn`, `Bun.lazy`, `Bun.build`. Node.js cannot run this code directly. The build step compiles it to a form that can be shipped.

Two distribution strategies exist. The simpler one bundles everything into a single JavaScript file that Bun executes. The more compatible one targets Node.js and ships a bundle without Bun-specific APIs. The choice depends on whether you want to require Bun as a runtime dependency.

For a Bun-first distribution, the binary itself is a compiled Bun executable — a self-contained binary that embeds the Bun runtime alongside the application code:

```typescript
// build.ts
import { $ } from 'bun'

const version = process.env.npm_package_version ?? '0.0.0'

await Bun.build({
  entrypoints: ['src/main.ts'],
  outdir: 'dist',
  target: 'bun',
  minify: true,
  sourcemap: 'external',
  define: {
    'process.env.APP_VERSION': JSON.stringify(version),
    'feature("COORDINATOR_MODE")': 'true',
    'feature("LEGACY_PERMISSION_UI")': 'false',
  },
})

// Compile to a self-contained binary for platform-specific distribution
if (process.env.BUILD_BINARY === '1') {
  await $`bun build --compile --minify --sourcemap src/main.ts --outfile dist/my-assistant`
}

console.log('Build complete:', version)
```

`Bun.build` with `target: 'bun'` produces a bundled JavaScript file that requires Bun to run. `--compile` produces a self-contained binary that embeds the runtime — no Bun installation required on the user's machine, but the binary is 60–80MB instead of a few hundred KB of JavaScript.

For npm distribution without requiring Bun, the target is `node` and Bun-specific APIs are shimmed or replaced:

```typescript
await Bun.build({
  entrypoints: ['src/main.ts'],
  outdir: 'dist',
  target: 'node',
  format: 'esm',
  minify: { syntax: true, identifiers: false }, // Keep identifiers for stack traces
  sourcemap: 'external',
  external: [
    // Node.js built-ins and C-addon packages are not bundled
    'fsevents',
    'better-sqlite3',
  ],
})
```

`minify.identifiers: false` preserves variable and function names. Minified identifiers make bundle size smaller but make stack traces from production bug reports unreadable even with source maps. Name preservation is the right tradeoff for a developer tool.

`external: ['fsevents', 'better-sqlite3']` excludes packages with native C addons. These cannot be bundled — the `.node` binary file must be present in `node_modules` at runtime. Marking them external tells Bun to leave the `require('fsevents')` call intact in the output rather than trying to inline it.

## Source Maps

Source maps connect the minified, bundled output back to the original TypeScript source. When a user reports a stack trace from their installation, the line numbers in the trace are from the bundle. Source maps let you translate those numbers back to the TypeScript file and line where the error actually originated.

The `sourcemap: 'external'` option in `Bun.build` writes `.js.map` files alongside the `.js` output. These files contain the full source mapping, including the original TypeScript source content embedded in the map (or referenced by path if `sourcesContent: false` is set).

For a published npm package, source maps are included but the original TypeScript source files are not. The map's `sources` array references the TypeScript file paths; those paths exist on the developer's machine but not on the user's. This is fine for translating stack traces during development. For a fully reproducible mapping on users' machines, the `sourcesContent` field embeds the source text directly in the map:

```typescript
await Bun.build({
  entrypoints: ['src/main.ts'],
  outdir: 'dist',
  sourcemap: 'external',
  // sourcesContent defaults to true — original source is embedded in the map
})
```

Embedded source content doubles the map file size but means any machine with the package installed can translate stack traces without access to the original repository. For a developer tool where users may file bug reports with stack traces, the size cost is worth it.

`NODE_OPTIONS='--enable-source-maps'` tells Node.js to apply source maps to stack traces automatically. Adding this to the binary's wrapper script means users see TypeScript line numbers in error output without any manual translation step.

## The `package.json` Binary Entry Point

The `bin` field in `package.json` maps a command name to the script that implements it:

```json
{
  "name": "my-assistant",
  "version": "1.0.0",
  "description": "An AI coding assistant",
  "bin": {
    "my-assistant": "./dist/cli.js"
  },
  "main": "./dist/main.js",
  "exports": {
    ".": {
      "import": "./dist/main.js",
      "require": "./dist/main.cjs"
    }
  },
  "files": [
    "dist/",
    "LICENSE",
    "README.md"
  ],
  "engines": {
    "node": ">=18.0.0"
  },
  "scripts": {
    "build": "bun run build.ts",
    "prepublishOnly": "bun run build"
  }
}
```

When the user runs `npm install -g my-assistant`, npm reads the `bin` field and creates a symlink (on Unix) or a `.cmd` shim (on Windows) from `my-assistant` to `./dist/cli.js` in the global npm bin directory. After installation, `my-assistant` on the terminal invokes `./dist/cli.js`.

`files` controls what goes into the published package. Only `dist/`, `LICENSE`, and `README.md` are included. Source files (`src/`), test files, build configuration, and development dependencies stay out of the published tarball. The smaller the published package, the faster `npm install` completes.

`prepublishOnly` runs the build automatically before `npm publish`. This prevents accidentally publishing a stale `dist/` from a previous build run.

## The CLI Entry Point

`dist/cli.js` is the file that runs when the user types `my-assistant`. It needs a shebang line so the operating system knows which interpreter to use:

```typescript
// src/cli.ts — the binary entry point
#!/usr/bin/env node

import { parseArgs } from './args.js'
import { runCli } from './main.js'

const args = parseArgs(process.argv.slice(2))
runCli(args).catch((err) => {
  console.error(err.message)
  process.exit(1)
})
```

The shebang `#!/usr/bin/env node` tells Unix systems to run the file with whatever `node` is on the PATH. On Windows, the shebang is ignored — npm's `.cmd` shim handles interpreter selection instead.

After the build, the output file needs the executable bit set. Bun's build does not set it automatically; a post-build script does:

```typescript
// In build.ts, after Bun.build completes:
await fs.chmod('dist/cli.js', 0o755)
```

Without the executable bit on Unix, the symlink that `npm install -g` creates points to a non-executable file. Running `my-assistant` produces `Permission denied` rather than launching the assistant. The chmod in the build script prevents this.

## Cross-Platform Shell Detection

The `BashTool` from chapter 13 runs shell commands. On macOS and Linux, `/bin/bash` is available. On Windows, it is not. The tool must detect the available shell and adapt:

```typescript
export function detectShell(): { command: string; args: string[] } {
  if (process.platform === 'win32') {
    return detectWindowsShell()
  }
  return { command: '/bin/bash', args: ['-c'] }
}

function detectWindowsShell(): { command: string; args: string[] } {
  // Prefer Git Bash when available — it provides Unix tools
  const gitBashPaths = [
    'C:\\Program Files\\Git\\bin\\bash.exe',
    'C:\\Program Files (x86)\\Git\\bin\\bash.exe',
    process.env.GIT_BASH_PATH,
  ].filter(Boolean) as string[]

  for (const gitBash of gitBashPaths) {
    if (existsSync(gitBash)) {
      return { command: gitBash, args: ['-c'] }
    }
  }

  // Fall back to PowerShell Core if available
  const pwshPaths = [
    process.env.PWSH_PATH,
    'C:\\Program Files\\PowerShell\\7\\pwsh.exe',
  ].filter(Boolean) as string[]

  for (const pwsh of pwshPaths) {
    if (existsSync(pwsh)) {
      return { command: pwsh, args: ['-Command'] }
    }
  }

  // Last resort: Windows PowerShell (always present on Windows)
  return { command: 'powershell.exe', args: ['-Command'] }
}
```

The preference order matters. Git Bash provides Unix-compatible commands (`ls`, `grep`, `sed`, `awk`) that many shell commands in the wild assume are available. PowerShell has a different command vocabulary — `Get-ChildItem` not `ls`, `Select-String` not `grep`. An assistant running user-supplied shell commands produces better results when the shell matches what the user expects.

`GIT_BASH_PATH` and `PWSH_PATH` let users configure non-default installation paths via environment variable. This handles installations in unusual locations without requiring code changes.

Path separators are a second cross-platform concern. File paths in tool results use the OS-native separator (`\` on Windows, `/` on Unix). The assistant normalizes all paths to forward slashes internally and converts to platform-native only at the boundary where shell commands are constructed:

```typescript
export function toPlatformPath(posixPath: string): string {
  if (process.platform === 'win32') {
    return posixPath.replace(/\//g, '\\')
  }
  return posixPath
}

export function toInternalPath(platformPath: string): string {
  return platformPath.replace(/\\/g, '/')
}
```

Internal path handling always uses `/`. The model's context always uses `/`. Only the `BashTool` and `FileReadTool` boundary functions convert. This keeps the rest of the codebase platform-agnostic — no `path.join` calls using `\\` appear outside these two functions.

## Versioning

The package follows semantic versioning. The version field in `package.json` is the source of truth; the `APP_VERSION` constant in the build is derived from it at build time via `process.env.npm_package_version`.

Version bumps follow the semver contract:

- **Patch** (`1.0.0` → `1.0.1`): bug fixes, no API or behavior changes
- **Minor** (`1.0.0` → `1.1.0`): new features, backwards compatible
- **Major** (`1.0.0` → `2.0.0`): breaking changes to CLI flags, config file format, or tool API

The `version` command prints the current version and exits:

```typescript
if (args.version) {
  console.log(process.env.APP_VERSION ?? 'dev')
  process.exit(0)
}
```

`process.env.APP_VERSION` is set at build time by the `define` field in `Bun.build`. In development (when running via `bun run src/main.ts` without a build), it falls back to `'dev'`. The version string visible to users is always the build-time stamp, not a runtime read of `package.json`.

The auto-updater (when enabled) uses this version string to check for newer releases:

```typescript
export async function checkForUpdate(currentVersion: string): Promise<string | null> {
  try {
    const response = await fetch(
      'https://registry.npmjs.org/my-assistant/latest',
      { signal: AbortSignal.timeout(3_000) }
    )
    if (!response.ok) return null

    const data = await response.json() as { version: string }
    const latest = data.version

    if (semverGt(latest, currentVersion)) {
      return latest
    }
    return null
  } catch {
    return null
  }
}
```

The check runs in the background during session startup and shows a one-line notice if a newer version is available: `Update available: 1.2.0 → 1.3.0. Run: npm install -g my-assistant`. It does not interrupt the session or auto-install — the user decides when to update.

## The Release Script

Publishing a release involves several steps that must happen in order and that each have failure modes. A release script codifies the process:

```typescript
// scripts/release.ts
import { $ } from 'bun'
import { parseArgs } from 'util'

const { values } = parseArgs({
  args: process.argv.slice(2),
  options: {
    bump: { type: 'string' }, // 'patch' | 'minor' | 'major'
    dry: { type: 'boolean', default: false },
  },
})

const bump = values.bump
if (bump !== 'patch' && bump !== 'minor' && bump !== 'major') {
  console.error('Usage: bun scripts/release.ts --bump patch|minor|major')
  process.exit(1)
}

// 1. Verify working directory is clean
const status = await $`git status --porcelain`.text()
if (status.trim() && !values.dry) {
  console.error('Working directory is not clean. Commit or stash changes first.')
  process.exit(1)
}

// 2. Run tests
console.log('Running tests...')
await $`bun test`

// 3. Bump version
console.log(`Bumping ${bump} version...`)
await $`npm version ${bump} --no-git-tag-version`

const newVersion = (JSON.parse(await Bun.file('package.json').text()) as { version: string }).version
console.log(`New version: ${newVersion}`)

// 4. Build
console.log('Building...')
await $`bun run build`

// 5. Verify the binary works
console.log('Verifying binary...')
const versionOutput = await $`node dist/cli.js --version`.text()
if (!versionOutput.includes(newVersion)) {
  console.error(`Binary reports version ${versionOutput.trim()}, expected ${newVersion}`)
  process.exit(1)
}

// 6. Commit, tag, and push
if (!values.dry) {
  await $`git add package.json`
  await $`git commit -m "chore: release v${newVersion}"`
  await $`git tag v${newVersion}`
  await $`git push origin main --tags`
}

// 7. Publish to npm
if (!values.dry) {
  await $`npm publish --access public`
  console.log(`Published v${newVersion} to npm.`)
} else {
  console.log(`Dry run complete. Would have published v${newVersion}.`)
}
```

Each step is a potential failure point. The script fails fast — if tests fail, no version bump happens. If the build fails, no commit is made. If the binary does not report the expected version, the publish is blocked. The `--dry` flag runs every step except the git push and npm publish, letting you verify the full sequence without publishing.

The version verification step (`node dist/cli.js --version`) catches a class of bug where the build output does not include the version stamp. This happens when the build.ts `define` configuration is wrong or when the entry point does not properly reference `process.env.APP_VERSION`. Catching it before publishing means users never see a release where `--version` reports `undefined`.

## The `files` Audit

Before publishing, verify that the `files` field in `package.json` includes exactly what it should and nothing more. The `npm pack --dry-run` command lists every file that would be included in the tarball:

```
$ npm pack --dry-run

npm notice
npm notice 📦  my-assistant@1.0.0
npm notice === Tarball Contents ===
npm notice 14.3kB  dist/cli.js
npm notice  1.2kB  dist/cli.js.map
npm notice  892kB  dist/main.js
npm notice   48kB  dist/main.js.map
npm notice  2.1kB  LICENSE
npm notice  4.8kB  README.md
npm notice === Tarball Details ===
npm notice name:          my-assistant
npm notice version:       1.0.0
npm notice filename:      my-assistant-1.0.0.tgz
npm notice package size:  312.4 kB
npm notice unpacked size: 963.2 kB
npm notice shasum:        a4f2...
npm notice integrity:     sha512-...
npm notice total files:   6
```

Six files, ~1MB unpacked — that is a lean package. The check to run mentally against this list: Are any source files (`src/`) included? No. Are any test files included? No. Is `node_modules/` included? No (it never is, by npm default). Are the `.js.map` files included? Yes — source maps are distributed with the package.

A common mistake is forgetting to build before running `npm pack`. The `prepublishOnly` script in `package.json` prevents this for `npm publish`, but `npm pack` does not run `prepublishOnly` by default. Running `bun run build && npm pack --dry-run` ensures the audit reflects the actual publish output.

## Installing and Testing the Package Locally

Before publishing to the registry, install the package locally to verify the complete user experience:

```bash
# Pack the tarball
npm pack

# Install from the local tarball
npm install -g ./my-assistant-1.0.0.tgz

# Test the installed binary
my-assistant --version
my-assistant "list the files in src/"

# Uninstall
npm uninstall -g my-assistant
```

This flow exercises the entire distribution path: build output, `files` inclusion, shebang handling, cross-platform path resolution, and the actual user experience of running the installed command. Issues found here — a missing file, a wrong shebang, a Windows path error — are caught before users encounter them.

The CI pipeline runs this check on every pull request targeting the release branch, on macOS, Linux, and Windows runners:

```yaml
# .github/workflows/release-check.yml
jobs:
  install-check:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
      - run: bun install
      - run: bun run build
      - run: npm pack
      - run: npm install -g ./my-assistant-*.tgz
      - run: my-assistant --version
      - run: my-assistant --help
```

The matrix runs the same install-and-smoke-test on all three platforms simultaneously. A release that would fail on Windows due to a path separator bug is caught in CI before it reaches users on any platform.

## What Ships

After `npm publish`, users anywhere in the world run `npm install -g my-assistant` and get:

- A `my-assistant` command on their PATH
- A bundled JavaScript file with source maps for debugging
- Cross-platform shell detection that works without configuration on macOS, Linux, and Windows
- Automatic update checking that notifies without interrupting
- A version string embedded at build time that is always accurate

The thirty-four chapters have built every layer: the terminal UI, the streaming API client, the tool system, the permission pipeline, the MCP integration, the multi-agent coordinator, the configuration system, the IDE bridge, the LSP client, the telemetry infrastructure, the feature flag system, and the performance optimizations that keep it fast. This final chapter puts all of it in a box and ships it.

The assistant works on your machine. Now it works on every machine.
