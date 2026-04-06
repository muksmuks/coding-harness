# Chapter 19: Security Patterns

The security challenges in a coding assistant are not the classic web application problems — no SQL injection, no XSS, no session fixation. The threat model is different: a language model generating commands and code that execute directly on the user's machine, with access to the filesystem, network, and shell. The dangerous scenarios are command injection through crafted inputs, path traversal when the model constructs file paths, secrets appearing in tool results and flowing into the conversation context, and API credentials stored where other processes or users can read them. Each of these has a specific mitigation, and none of them can be handled generically.

## The Limits of Regex for Shell Analysis

Chapter 13 introduced `validateCommand` with a set of regex patterns that block command substitution, IFS injection, and Zsh-specific dangerous builtins. Those patterns work for the obvious cases, but shell syntax is context-sensitive in ways that regex cannot handle correctly. Consider the `find` command:

```bash
find . -name "*.ts" -exec rm {} \;
```

The `\;` at the end is an argument to `-exec`, not a shell statement separator. A regex that looks for `;` would flag this as a compound command. A regex that strips backslash-escaped characters first might incorrectly normalize `\;` to `;` and then flag it. Either way, the regex is wrong.

The Claude Code source uses a pure-TypeScript implementation of the tree-sitter-bash grammar to parse shell commands into an AST before any security analysis. The key insight is that the parser understands shell syntax structurally — `\;` in a `word` node is not the same as `;` in a `list` node, no matter how the surrounding text looks.

The parser produces a node tree where each node has a `type`, `text`, and character-range positions:

```typescript
type TsNode = {
  type: string
  text: string
  startIndex: number   // UTF-8 byte offset
  endIndex: number
  children: TsNode[]
}
```

The security analysis then walks this tree rather than matching against the raw command string. The `analyzeCommand` function produces a structured `TreeSitterAnalysis` result from four separate passes through the AST:

```typescript
type TreeSitterAnalysis = {
  quoteContext: QuoteContext         // which characters are inside quotes
  compoundStructure: CompoundStructure  // &&, ||, ;, pipelines, subshells
  hasActualOperatorNodes: boolean    // distinguishes \; (word) from ; (operator)
  dangerousPatterns: DangerousPatterns  // command substitution, process substitution, etc.
}
```

The `hasActualOperatorNodes` check is what solves the `find -exec \;` false positive. Tree-sitter parses `\;` as a `word` node — it's an argument — while a real `;` statement separator appears as a `;` operator node inside a `list` node. The security validator checks `hasActualOperatorNodes` before reporting that a command contains compound operators. If no actual operator nodes exist in the AST, there are no compound operators regardless of what the raw string contains.

## Quote Context Extraction

Command substitution patterns like `$()` and `` ` `` are dangerous only when they're unquoted. Inside single quotes, `$(cmd)` is literal text with no expansion. Inside double quotes, it still expands — which is why the analysis distinguishes three levels of quote context:

```typescript
type QuoteContext = {
  withDoubleQuotes: string    // single-quoted content removed, double-quoted content kept
  fullyUnquoted: string       // all quoted content removed  
  unquotedKeepQuoteChars: string  // content removed but quote characters preserved
}
```

`fullyUnquoted` is what gets scanned for dangerous patterns. If `$()` appears in `fullyUnquoted`, it's executing outside any quoting context. If it only appears in the original string but not in `fullyUnquoted`, it's inside a single-quoted section and is safe.

The extraction works by collecting quote spans from the AST in a single tree walk. Tree-sitter node types map directly to quoting semantics: `raw_string` is a single-quoted span (`'...'`), `string` is double-quoted (`"..."`), `ansi_c_string` is the `$'...'` ANSI-C escape form, and `heredoc_redirect` nodes with quoted delimiters (`<<'EOF'`) are literal bodies with no expansion. Unquoted heredocs (`<<EOF`) are left in place because bash expands `$()` and `${}` inside them.

```typescript
function collectQuoteSpans(node: TsNode, out: QuoteSpans, inDouble: boolean): void {
  switch (node.type) {
    case 'raw_string':
      out.raw.push([node.startIndex, node.endIndex])
      return  // single-quoted: no nested expansions possible
    case 'string':
      if (!inDouble) out.double.push([node.startIndex, node.endIndex])
      for (const child of node.children) {
        collectQuoteSpans(child, out, true)  // content may have nested raw_string
      }
      return
    // ... heredoc_redirect handling
  }
  for (const child of node.children) collectQuoteSpans(child, out, inDouble)
}
```

The single-pass design matters here. The naive approach walks the tree five times — once per node type being collected. The optimized version collects all span types in a single recursion, tracking `inDouble` state to correctly attribute nested quotes (the `'hi'` inside `"$(echo 'hi')"` is a real single-quoted span, but `$(echo ...)` inside a double-quoted string still expands, so the outer `string` span should not be treated as literal).

## Path Traversal Defense

When the model constructs a file path to read or edit, it has to be an absolute path. Relative paths create path traversal opportunities: if the model generates `../../../etc/passwd` as a file path, and the tool naively resolves it against the current working directory, it reads a file it shouldn't.

The two-layer defense is: require absolute paths in the schema (Zod validation, covered in Chapter 17), and then verify the resolved path is within a permitted directory:

```typescript
function isWithinDirectory(filePath: string, directory: string): boolean {
  const resolved = resolve(filePath)
  const resolvedDir = resolve(directory) + sep
  return resolved.startsWith(resolvedDir) || resolved === resolve(directory)
}
```

`resolve` normalizes the path — collapsing `..` components, resolving symlinks in the path prefix, expanding `~`. After normalization, a simple prefix check is sound: if the normalized absolute path starts with the normalized directory path followed by the separator, it's inside the directory.

The separator suffix is important. Without it, a directory `/home/user/project` would appear to contain `/home/user/project-evil` because `project-evil` starts with `project`. With the suffix, `/home/user/project/` is only a prefix of paths that are actually inside the directory.

Symlinks require additional care. `resolve` resolves symlinks in intermediate path components but does not resolve the final component. So if `file.ts` is a symlink to `/etc/passwd`, `resolve('/home/user/project/file.ts')` returns `/home/user/project/file.ts`, not `/etc/passwd`. The file read then follows the symlink at the OS level. The correct defense is to `realpath` the full path — including the final component — before the containment check:

```typescript
import { realpathSync } from 'fs'

function isWithinDirectoryStrict(filePath: string, directory: string): boolean {
  try {
    const real = realpathSync(filePath)
    const realDir = realpathSync(directory) + sep
    return real.startsWith(realDir)
  } catch {
    // File doesn't exist yet — fall back to resolve-based check
    return isWithinDirectory(filePath, directory)
  }
}
```

The `try/catch` handles the case where the file doesn't exist yet (a write to a new file). `realpathSync` throws on missing files, so the fallback to the `resolve`-based check covers new-file paths. For reads, if the file doesn't exist, the read will fail with a normal ENOENT error anyway.

On Windows, path canonicalization has one more twist: UNC paths. `\\server\share\path` resolves differently from `C:\path`, and naive string operations on Windows paths can produce incorrect results when mixed-case drive letters or forward slashes are used. The `expandPath` function from Chapter 12 handles the tilde expansion and blocks UNC paths explicitly — the chapter 12 code rejects any path where the resolved form starts with `\\` on Windows.

## Secret Scanning: Preventing Credential Leakage

The model reads files and collects tool output as part of its work. If a source file contains a hardcoded API key, the model reads it and the key lands in the conversation context — where it could appear in logs, be sent to telemetry endpoints, or simply remain in the conversation history longer than necessary. Secret scanning intercepts content before it reaches the context and either redacts it or warns the user.

The scanner uses curated patterns from the gitleaks project — a well-maintained open-source secret detector — with modifications to handle JavaScript's regex limitations compared to Go's regex engine. The rule set covers cloud provider credentials, AI API keys, version control tokens, payment processors, and private key blocks:

```typescript
type SecretRule = {
  id: string       // gitleaks rule ID, e.g. "github-pat"
  source: string   // regex source string
  flags?: string   // optional JS regex flags
}

const SECRET_RULES: SecretRule[] = [
  {
    id: 'aws-access-token',
    source: '\\b((?:A3T[A-Z0-9]|AKIA|ASIA|ABIA|ACCA)[A-Z2-7]{16})\\b',
  },
  {
    id: 'github-pat',
    source: 'ghp_[0-9a-zA-Z]{36}',
  },
  {
    id: 'private-key',
    source: '-----BEGIN[ A-Z0-9_-]{0,100}PRIVATE KEY(?: BLOCK)?-----[\\s\\S-]{64,}?-----END[ A-Z0-9_-]{0,100}PRIVATE KEY(?: BLOCK)?-----',
    flags: 'i',
  },
  // ... 30+ more rules
]
```

The Anthropic API key pattern deserves special treatment. The literal `sk-ant-api` prefix cannot appear as a string constant in the assistant's own source code, because the build process checks for leaked secrets in the bundle. The source assembles it at runtime:

```typescript
const ANT_KEY_PFX = ['sk', 'ant', 'api'].join('-')
// Results in 'sk-ant-api' at runtime without the literal in source
```

This is not security through obscurity — the pattern is not secret. It's a build-time constraint: the excluded-strings check that prevents hardcoded API keys from entering the distribution bundle would flag its own detection pattern.

Patterns are compiled lazily on first scan. Compilation is expensive, and the scanner is only invoked for content that might be shared or uploaded — not for every file read. The compiled rules are cached and reused:

```typescript
let compiledRules: Array<{ id: string; re: RegExp }> | null = null

function getCompiledRules(): Array<{ id: string; re: RegExp }> {
  if (compiledRules === null) {
    compiledRules = SECRET_RULES.map(r => ({
      id: r.id,
      re: new RegExp(r.source, r.flags),
    }))
  }
  return compiledRules
}
```

The public `scanForSecrets` function returns match metadata without the matched text. This is a deliberate design choice: the function's purpose is to detect that a secret exists, not to extract it. Returning the actual match value would create a new exposure channel — the detection infrastructure itself becoming a way to read secrets:

```typescript
type SecretMatch = {
  ruleId: string   // "github-pat"
  label: string    // "GitHub PAT"
}

export function scanForSecrets(content: string): SecretMatch[] {
  const matches: SecretMatch[] = []
  const seen = new Set<string>()

  for (const rule of getCompiledRules()) {
    if (seen.has(rule.id)) continue
    if (rule.re.test(content)) {
      seen.add(rule.id)
      matches.push({ ruleId: rule.id, label: ruleIdToLabel(rule.id) })
    }
  }

  return matches
}
```

When content needs to be written to disk with secrets neutralized, `redactSecrets` replaces matched values with `[REDACTED]` while preserving surrounding boundary characters (quotes, semicolons, whitespace) that are captured in the regex but are not part of the secret itself:

```typescript
export function redactSecrets(content: string): string {
  for (const re of getRedactRules()) {
    content = content.replace(re, (match, g1) =>
      typeof g1 === 'string' ? match.replace(g1, '[REDACTED]') : '[REDACTED]'
    )
  }
  return content
}
```

The group-based replacement — replacing only the captured group `g1` rather than the full `match` — is what preserves the boundary characters. A pattern like `\b(ghp_[0-9a-zA-Z]{36})(?:[\x60'"\s;])` captures the token in group 1 and uses boundary characters outside the group. `match.replace(g1, '[REDACTED]')` swaps the token while keeping the trailing quote or semicolon in place.

## Secure Credential Storage

The API key the user enters at setup needs to persist between sessions. Storing it in a plain text config file is convenient but dangerous: config files land in dotfiles repos, get synced to cloud backup services, and are readable by any process running as the same user. The right storage backend is the OS credential store.

The `SecureStorage` interface abstracts over the three possible backends:

```typescript
type SecureStorageData = Record<string, unknown>

interface SecureStorage {
  name: string
  read(): SecureStorageData | null
  readAsync(): Promise<SecureStorageData | null>
  update(data: SecureStorageData): { success: boolean; warning?: string }
  delete(): boolean
}
```

On macOS, the implementation uses the `security` command-line tool to interact with the system Keychain:

```typescript
const macOsKeychainStorage: SecureStorage = {
  name: 'keychain',
  read(): SecureStorageData | null {
    const result = execSync(
      `security find-generic-password -a "${username}" -w -s "${serviceName}"`
    )
    return result ? JSON.parse(result) : null
  },
  update(data: SecureStorageData): { success: boolean } {
    const hexValue = Buffer.from(JSON.stringify(data), 'utf-8').toString('hex')
    // Prefer stdin to avoid secret appearing in process monitor's argv view
    execaSync('security', ['-i'], {
      input: `add-generic-password -U -a "${username}" -s "${serviceName}" -X "${hexValue}"\n`
    })
    return { success: true }
  },
}
```

The hex encoding for the value is a security measure in its own right: the raw JSON would appear in process monitoring tools (like macOS Activity Monitor's "Open Files and Ports" view, or `ps aux`) if passed as a command-line argument. Hex encoding doesn't prevent a determined attacker with process visibility, but it defeats naive plaintext-grep rules in endpoint security products.

The stdin preference (`security -i`) is more significant. When using stdin, the only argument visible in process monitors is `security -i` — the payload is not in `argv` at all. The fallback to `argv` only happens when the payload exceeds the 4032-byte stdin buffer limit of the `security` command (documented behavior: the buffer is 4096 bytes minus headroom for line-terminator edge cases). Even then, hex encoding in argv is better than plaintext.

The `update` path clears the cache before writing and refreshes it after:

```typescript
clearKeychainCache()
// ... write to keychain ...
keychainCacheState.cache = { data, cachedAt: Date.now() }
```

The cache prevents repeated `security` subprocess spawns on every API request. The cache TTL is long (several minutes) because keychain reads are the dominant startup latency on macOS — two sequential `security` spawns cost about 65ms total. By firing both reads in parallel at startup via `startKeychainPrefetch()`, the actual latency is the maximum of the two rather than their sum, and both values are warm in the cache before the first API request.

On non-macOS systems, the fallback is a plain-text JSON file in the config directory with restrictive file permissions (`chmod 600`). This is not as secure as a system credential store, but it's better than a world-readable config file, and it's the right tradeoff for Linux environments where a system keychain may not be available:

```typescript
export function getSecureStorage(): SecureStorage {
  if (process.platform === 'darwin') {
    return createFallbackStorage(macOsKeychainStorage, plainTextStorage)
  }
  // TODO: add libsecret support for Linux
  return plainTextStorage
}
```

`createFallbackStorage` composes two backends into one: try the primary, fall back to the secondary if the primary fails. The composition logic handles a subtle migration case: when the primary succeeds for the first time after data was only in the secondary, it deletes the secondary copy. This prevents a stale secondary entry from shadowing the primary after a credential refresh — the secondary would still hold the old token while the primary holds the new one, and without the deletion, any read failure on the primary would serve the rotated-away token from the secondary.

## Preventing Information Leakage Through Tool Results

Tool results flow directly into the conversation context. If a file read returns a 10,000-line file and the first 1000 lines contain an `.env` file with hardcoded credentials, those credentials are now in the model's context. The model might mention them in its response, or they might appear in logged conversation histories.

The mitigations are layered:

**Output limits** cap how much content from any single tool call enters the context. The `FileReadTool` has a maximum token budget; the `BashTool` has a maximum character limit on stdout. These limits exist primarily for cost and context window reasons, but they also bound the amount of sensitive content that can leak from a single tool call.

**Path blocking** prevents reads of well-known credential files. The list of blocked paths from Chapter 12 covers `/dev/random` and similar device files, but the permission system's protected namespace check adds coverage for `.ssh/` directories, `.aws/credentials`, and similar sensitive paths. A file read of `~/.aws/credentials` would trigger the `safetyCheck` reason type and require explicit user approval.

**Secret scanning at the boundaries** is the most direct defense. When content is about to leave the local machine — uploaded to a sync service, sent to a remote API for team features — `scanForSecrets` runs first. If it finds a match, the upload is blocked and the user is shown which type of secret was detected (but not its value).

The scanning is deliberately not applied to every tool result that enters the model's context. Running 35 compiled regexes against every file read would add measurable latency to every tool call. The scan runs at the exfiltration boundary — the point where content leaves the user's machine — not at every internal transit point.

## The Defense-in-Depth Principle

None of these mechanisms is individually sufficient. The tree-sitter analysis catches command injection that regex misses, but it doesn't help if the model is allowed to write to shell config files. The path containment check prevents directory traversal, but it doesn't help if the allowed directory contains credential files. Secret scanning prevents upload leakage, but it doesn't help if credentials appear in a logged conversation that never leaves the machine.

What they share is that each mechanism operates at a specific boundary — command execution, file access, external upload — and handles threats specific to that boundary. The Zod schema validation from Chapter 17 is a security mechanism too, at the input boundary. The permission system from Chapter 18 is a security mechanism at the authorization boundary. Together they implement a defense-in-depth posture where an attacker (or a misbehaving model) has to defeat multiple independent controls to cause harm.

The practical implication for building your own coding assistant: add security at each boundary as you build it. Don't plan to add "a security layer" at the end. By the time you're done, the surface area will have grown too large to reason about holistically, and the fixes will require restructuring code that's already been built around. The tree-sitter analysis belongs in the shell tool. The path containment check belongs in the file tools. The secret scanner belongs at the upload boundary. Each is small and easy to add when the boundary is first being built, and each would be a significant retrofit if deferred.
