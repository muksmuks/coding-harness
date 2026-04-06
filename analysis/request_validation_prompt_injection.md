# Request Validation & Prompt Injection Defense

## Overview

Claude Code applies multiple layers of validation against prompt injection and related attacks. These defenses operate at the Unicode level, shell parser level, AI classifier level, and network level.

---

## 1. Unicode / Hidden Character Sanitization

**File:** `src/utils/sanitization.ts`

The primary prompt injection defense. Applied to all incoming content from external sources (MCP tool results, web fetch, file reads):

- **NFKC normalization** — decomposes composed Unicode sequences
- **Unicode property class stripping** — removes `\p{Cf}` (format chars), `\p{Co}` (private use), `\p{Cn}` (unassigned)
- **Explicit range scrubbing:**
  - Zero-width spaces `\u200B-\u200F`
  - RTL/LTR marks `\u202A-\u202E`
  - Directional isolates `\u2066-\u2069`
  - BOM `\uFEFF`
  - Private use area `\uE000-\uF8FF`
- Runs iteratively up to 10 times until stable (prevents nested encoding escapes)
- Applied recursively to nested objects/arrays via `recursivelySanitizeUnicode()`

This was specifically added in response to [HackerOne #3086545](https://embracethered.com/blog/posts/2024/hiding-and-finding-text-with-unicode-tags/) — a real attack where invisible Unicode tag characters were used to inject hidden instructions into MCP tool results.

---

## 2. Bash / Shell Command Injection

**File:** `src/tools/BashTool/bashSecurity.ts`

Before executing any shell command, a parser-based security check runs:

- Blocks **command substitution**: `$()`, `${}`, `` ` `` (backticks), `<()`, `>()`
- Blocks **Zsh-specific bypass vectors**: `=cmd` (equals expansion), `zmodload`, `emulate`, `zpty`, `ztcp`, etc.
- Blocks **heredoc-in-substitution**: `$(<<`
- Blocks **PowerShell comment syntax** (`<#`) even in Bash context (defense-in-depth)
- Checks for malformed tokens and shell quote bugs via AST parsing

---

## 3. AI Classifier (Auto Mode) — Transcript-Based Validation

**File:** `src/utils/permissions/yoloClassifier.ts`

When running in auto/yolo mode, a two-stage AI classifier evaluates each tool call:

**Stage 1 — Fast** (`max_tokens: 64`): returns `<block>yes/no</block>`
**Stage 2 — Thinking** (`max_tokens: 4096`): full chain-of-thought reasoning with `<thinking>` + `<reason>`

Key anti-manipulation design: **assistant text is stripped from the classifier's input**. The classifier only sees user messages and tool calls — not Claude's own reasoning — so Claude cannot manipulate its classifier by writing "this is safe" in its thinking.

Denial limits prevent infinite rejection loops:
```
maxConsecutive: 3   → fall back to interactive user prompt
maxTotal: 20        → fall back to interactive user prompt
```

---

## 4. SSRF Guard

**File:** `src/utils/hooks/ssrfGuard.ts`

For HTTP hooks making outbound requests, DNS resolution is validated before connection:

- Blocks private ranges: `10.x.x.x`, `172.16-31.x.x`, `192.168.x.x`
- Blocks link-local/cloud metadata: `169.254.0.0/16` (AWS metadata), `100.64.0.0/10` (Alibaba)
- Blocks IPv6 unique-local (`fc00::/7`) and link-local (`fe80::/10`)
- Handles **IPv4-mapped IPv6** addresses (e.g. `::ffff:169.254.169.254`) to prevent bypass via hex encoding
- Loopback (`127.x.x.x`, `::1`) is intentionally **allowed** for local dev hooks
- Validation happens at the `dns.lookup` callback — the same IP that's validated is the one used for the TCP connection (no TOCTOU rebind window)

---

## 5. Tool-Level Permission Pipeline (8-Stage)

**File:** `src/utils/permissions/permissions.ts`

Every tool call passes through:

| Stage | What happens |
|---|---|
| 1 | Tool's own `checkPermissions()` — path scope, command parsing |
| 2 | Allow rules → approve immediately if matched |
| 3 | Deny rules → reject immediately if matched |
| 4 | Ask rules → force interactive prompt |
| 5 | `PermissionRequest` hooks (user-defined shell scripts) |
| 6 | AI classifier (auto mode only) |
| 7 | Interactive user prompt (default/plan mode) |
| 8 | Mode enforcer (`dontAsk` converts remaining `ask` → `deny`) |

---

## 6. Path Traversal Prevention

**File:** `src/bridge/bridgeApi.ts`

Server-provided IDs used in URL construction are validated to block path traversal (`../../admin`) and injection via slashes, dots, or other special characters.

---

## What Is NOT Defended at the Code Level

- **Semantic prompt injection** (e.g. "ignore previous instructions" in plain ASCII) — this is a model-level problem, not handled by syntax filtering
- **Prompt injection from file contents or web pages** that don't use Unicode tricks — Claude relies on its own judgment and the auto-mode classifier, not code-level filtering of arbitrary text content

---

## Summary Table

| Attack Vector | Defense Mechanism | File |
|---|---|---|
| Unicode hidden characters | NFKC normalization + character range stripping | `src/utils/sanitization.ts` |
| Shell command injection | AST-based parser, command substitution blocklist | `src/tools/BashTool/bashSecurity.ts` |
| Prompt injection via tool results | Unicode sanitization + AI classifier | `src/utils/sanitization.ts`, `src/utils/permissions/yoloClassifier.ts` |
| SSRF via HTTP hooks | DNS-validated lookup before TCP connect | `src/utils/hooks/ssrfGuard.ts` |
| Path traversal via IDs | Regex validation on bridge IDs | `src/bridge/bridgeApi.ts` |
| Unauthorized tool execution | 8-stage permission pipeline | `src/utils/permissions/permissions.ts` |
