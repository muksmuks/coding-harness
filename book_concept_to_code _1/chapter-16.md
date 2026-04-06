# Chapter 16: Web Tools

The tools built so far operate entirely within the local filesystem and shell. That covers most coding tasks, but not all of them. A developer asks "how do I configure CORS in Express 5?" or "what does this error code mean in the AWS SDK?". Those questions have answers on the web, and a coding assistant that can read documentation directly is significantly more useful than one that can only reason about what was in its training data.

Adding a `WebFetchTool` means giving the assistant the ability to read any URL the user points it at — documentation, API references, GitHub issues, Stack Overflow answers. Done naively, this is also a significant security surface. This chapter builds the fetch tool with the full stack of safeguards the Claude Code source applies: URL validation, redirect control, a blocklist preflight, an LRU cache, and HTML-to-Markdown conversion that strips the noise from web pages before they reach the model.

By the end of this chapter, the assistant can fetch and summarize any public web page, with the model receiving clean Markdown rather than raw HTML.

## What the Tool Receives and Returns

The `WebFetchTool` schema takes two inputs: the URL to fetch, and a `prompt` describing what the model wants to know about the page. This two-field design is deliberate. Fetching a documentation page returns potentially hundreds of kilobytes of text. Rather than sending all of it to the main model, the Claude Code source summarizes it with a smaller, faster model (Haiku) using the user's prompt as the extraction instruction.

```typescript
// src/tools/WebFetchTool.ts
import { z } from 'zod'
import type { Tool } from '../types.js'

const inputSchema = z.object({
  url: z.string().url()
    .describe('The URL to fetch content from'),
  prompt: z.string()
    .describe('What to extract or summarize from the page'),
})

type WebFetchInput = z.infer<typeof inputSchema>
```

The output carries the HTTP status, the byte count of what was fetched, the processing time, and the final extracted text:

```typescript
interface WebFetchOutput {
  url: string
  code: number
  codeText: string
  bytes: number
  durationMs: number
  result: string  // the Haiku-summarized content
}
```

## URL Validation

The model generates the URL to fetch from context — the user's question, a previous search result, something in the code. Before making any network request, validate the URL:

```typescript
const MAX_URL_LENGTH = 2000

export function validateURL(url: string): { valid: boolean; reason?: string } {
  if (url.length > MAX_URL_LENGTH) {
    return { valid: false, reason: 'URL too long' }
  }

  let parsed: URL
  try {
    parsed = new URL(url)
  } catch {
    return { valid: false, reason: 'Invalid URL format' }
  }

  // Block non-HTTP protocols — no file://, ftp://, etc.
  if (!['http:', 'https:'].includes(parsed.protocol)) {
    return { valid: false, reason: `Protocol ${parsed.protocol} not allowed` }
  }

  // Block credentials in URL — they suggest private resources
  if (parsed.username || parsed.password) {
    return { valid: false, reason: 'URLs with credentials not supported' }
  }

  // Block single-label hostnames (localhost, internal hostnames)
  const parts = parsed.hostname.split('.')
  if (parts.length < 2) {
    return { valid: false, reason: 'Single-label hostnames not allowed' }
  }

  return { valid: true }
}
```

The single-label hostname check blocks `http://localhost`, `http://intranet`, and similar internal addresses. Without it, a prompt injection in a web page could cause the model to try fetching internal services on the developer's network.

HTTP URLs are upgraded to HTTPS before the request:

```typescript
function upgradeToHTTPS(url: string): string {
  const parsed = new URL(url)
  if (parsed.protocol === 'http:') {
    parsed.protocol = 'https:'
  }
  return parsed.toString()
}
```

## Redirect Safety

`fetch` and `axios` follow redirects automatically by default. That's a problem: a page at `docs.trusted.com/page` could redirect through several hops to an attacker-controlled domain, and the tool would silently follow the chain. The Claude Code source disables automatic redirect following and implements its own redirect logic with explicit hostname checking.

Only "safe" redirects are followed automatically — those that stay on the same effective hostname:

```typescript
// Permitted: www.example.com → example.com (removing www)
// Permitted: example.com → www.example.com (adding www)
// Permitted: example.com/page → example.com/other (same host, path change)
// Blocked:   example.com → evil.com (different host)
export function isPermittedRedirect(
  originalUrl: string,
  redirectUrl: string,
): boolean {
  try {
    const orig = new URL(originalUrl)
    const redir = new URL(redirectUrl)

    // Protocol must not change
    if (orig.protocol !== redir.protocol) return false
    // Port must not change
    if (orig.port !== redir.port) return false
    // No credentials in redirect target
    if (redir.username || redir.password) return false

    // Strip www. from both hostnames and compare
    const stripWww = (h: string) => h.replace(/^www\./, '')
    return stripWww(orig.hostname) === stripWww(redir.hostname)
  } catch {
    return false
  }
}
```

When a cross-host redirect is detected, the tool doesn't silently follow it or silently fail. It returns a structured message telling the model what happened and what URL it would need to fetch instead:

```typescript
type RedirectInfo = {
  type: 'redirect'
  originalUrl: string
  redirectUrl: string
  statusCode: number
}

// In the fetch implementation:
if (isRedirectToAnotherHost) {
  return {
    type: 'redirect',
    originalUrl: url,
    redirectUrl: resolvedRedirectUrl,
    statusCode: response.status,
  } satisfies RedirectInfo
}
```

The model receives a message like: "The URL redirects to a different host. Original: `http://docs.lib.com/api`. Redirect: `https://new-docs.lib.io/api`. To complete your request, use WebFetch with the redirect URL." This keeps the user in the loop about what's happening and prevents silent host-hopping.

## The Fetch Function

With `axios` configured to not follow redirects, the core fetch function handles status codes explicitly:

```typescript
import axios from 'axios'

const FETCH_TIMEOUT_MS = 60_000
const MAX_CONTENT_BYTES = 10 * 1024 * 1024  // 10 MB

export async function fetchWithPermittedRedirects(
  url: string,
  signal: AbortSignal,
  depth = 0,
): Promise<{ response: axios.AxiosResponse<ArrayBuffer> } | RedirectInfo> {
  const MAX_REDIRECTS = 10
  if (depth > MAX_REDIRECTS) {
    throw new Error(`Too many redirects (exceeded ${MAX_REDIRECTS})`)
  }

  try {
    const response = await axios.get<ArrayBuffer>(url, {
      signal,
      timeout: FETCH_TIMEOUT_MS,
      maxRedirects: 0,          // We handle redirects ourselves
      responseType: 'arraybuffer',
      maxContentLength: MAX_CONTENT_BYTES,
      headers: {
        Accept: 'text/markdown, text/html, */*',
        'User-Agent': 'Claude-Code/1.0 (claude.ai)',
      },
    })
    return { response }
  } catch (e) {
    if (axios.isAxiosError(e) && e.response) {
      const status = e.response.status
      if ([301, 302, 307, 308].includes(status)) {
        const location = e.response.headers.location as string | undefined
        if (!location) throw new Error('Redirect with no Location header')

        const redirectUrl = new URL(location, url).toString()

        if (isPermittedRedirect(url, redirectUrl)) {
          // Same host — follow automatically
          return fetchWithPermittedRedirects(redirectUrl, signal, depth + 1)
        } else {
          // Different host — surface to caller
          return { type: 'redirect', originalUrl: url, redirectUrl, statusCode: status }
        }
      }
    }
    throw e
  }
}
```

The `new URL(location, url)` call resolves relative redirect URLs (`/new-path`) against the request URL. Without this, a redirect to a relative path would fail to parse as an absolute URL.

## HTML to Markdown

Raw HTML is hostile to language models. It's dominated by tags, attributes, scripts, and style sheets that carry no semantic content. A 200 KB HTML page might contain 5 KB of actual readable text. The `turndown` library converts HTML to Markdown, stripping all that structural noise:

```typescript
// Lazy-initialize — turndown is ~1.4 MB of retained heap
// Don't pay that cost unless a web fetch is actually made
let turndownInstance: import('turndown') | undefined

async function getTurndown(): Promise<import('turndown')> {
  if (turndownInstance) return turndownInstance

  const { default: Turndown } = await import('turndown')
  turndownInstance = new Turndown()
  return turndownInstance
}

export async function htmlToMarkdown(html: string): Promise<string> {
  const td = await getTurndown()
  return td.turndown(html)
}
```

The lazy initialization pattern defers the `import('turndown')` until the first actual web fetch. At startup, your assistant loads instantly. The 1.4 MB of turndown code only enters memory when the model actually requests a URL.

After conversion, the Markdown is truncated to prevent a single web page from consuming the model's entire context window:

```typescript
const MAX_MARKDOWN_LENGTH = 100_000  // ~25K tokens

function truncateMarkdown(content: string): string {
  if (content.length <= MAX_MARKDOWN_LENGTH) return content
  return content.slice(0, MAX_MARKDOWN_LENGTH) + '\n\n[Content truncated due to length...]'
}
```

## LRU Caching

The same documentation page might be fetched multiple times in a session — once to understand the API, again to verify a specific method signature, again when the model wants to double-check a parameter. Without caching, each fetch is a full HTTP round-trip plus Markdown conversion.

An LRU cache with a TTL and byte-based size limit avoids this:

```typescript
import { LRUCache } from 'lru-cache'

type CacheEntry = {
  content: string
  bytes: number
  code: number
  codeText: string
  contentType: string
}

const CACHE_TTL_MS = 15 * 60 * 1000   // 15 minutes
const MAX_CACHE_BYTES = 50 * 1024 * 1024  // 50 MB

const URL_CACHE = new LRUCache<string, CacheEntry>({
  maxSize: MAX_CACHE_BYTES,
  ttl: CACHE_TTL_MS,
  // sizeCalculation must return a positive integer
  sizeCalculation: entry => Math.max(1, Buffer.byteLength(entry.content)),
})
```

`lru-cache`'s `maxSize` parameter works with `sizeCalculation` to evict by total bytes rather than entry count. This prevents a single large page fetch from filling the cache while small pages pile up, and ensures the 50 MB ceiling is respected regardless of how many or how few pages have been fetched.

## Preapproved Hosts

Some domains are documentation-only and universally safe for a coding assistant: `developer.mozilla.org`, `docs.python.org`, `react.dev`, `bun.sh`, and so on. The Claude Code source maintains a `PREAPPROVED_HOSTS` set of several dozen such domains. Requests to these hosts bypass the per-session permission prompt — the user doesn't need to approve `react.dev` every session.

The preapproved list is split at module load into two structures for efficient lookup: a `Set` for hostname-only entries (covering ~95% of lookups as O(1)), and a `Map<hostname, string[]>` for path-prefixed entries like `github.com/anthropics`:

```typescript
const PREAPPROVED_HOSTS = new Set([
  'developer.mozilla.org',
  'docs.python.org',
  'react.dev',
  'bun.sh',
  'www.typescriptlang.org',
  'nodejs.org',
  'pkg.go.dev',
  'doc.rust-lang.org',
  'docs.aws.amazon.com',
  // ... and many more
  'github.com/anthropics',  // path-scoped entry
])

// Split into hostname-only and path-prefixed at load time
const { HOSTNAME_ONLY, PATH_PREFIXES } = (() => {
  const hosts = new Set<string>()
  const paths = new Map<string, string[]>()

  for (const entry of PREAPPROVED_HOSTS) {
    const slash = entry.indexOf('/')
    if (slash === -1) {
      hosts.add(entry)
    } else {
      const host = entry.slice(0, slash)
      const path = entry.slice(slash)
      const existing = paths.get(host)
      if (existing) existing.push(path)
      else paths.set(host, [path])
    }
  }

  return { HOSTNAME_ONLY: hosts, PATH_PREFIXES: paths }
})()

export function isPreapprovedHost(hostname: string, pathname: string): boolean {
  if (HOSTNAME_ONLY.has(hostname)) return true

  const prefixes = PATH_PREFIXES.get(hostname)
  if (prefixes) {
    for (const prefix of prefixes) {
      // Enforce path segment boundary: "/anthropics" must not match "/anthropics-evil"
      if (pathname === prefix || pathname.startsWith(prefix + '/')) {
        return true
      }
    }
  }

  return false
}
```

The segment boundary check (`pathname.startsWith(prefix + '/')`) is a security detail: without it, `github.com/anthropics-evil/repo` would match the `github.com/anthropics` prefix and be treated as preapproved.

## Summarization with a Secondary Model

Once the page content is clean Markdown, it's summarized using a smaller, faster model. The main model asked a question and sent the URL; it doesn't need to read every word on the page — it needs the answer to its specific question.

```typescript
export async function applyPromptToContent(
  prompt: string,
  content: string,
  signal: AbortSignal,
): Promise<string> {
  const truncated = truncateMarkdown(content)

  const userMessage = `
Here is a web page's content as Markdown. Answer the following prompt based on this content:

<prompt>${prompt}</prompt>

<content>
${truncated}
</content>
  `.trim()

  // Use the smallest fast model for summarization
  const response = await anthropic.messages.create({
    model: 'claude-haiku-4-5',
    max_tokens: 2048,
    system: 'Extract the relevant information from the provided web page content to answer the user\'s prompt. Be concise and accurate.',
    messages: [{ role: 'user', content: userMessage }],
  }, { signal })

  const block = response.content[0]
  if (block?.type === 'text') return block.text
  return 'Could not extract content from page.'
}
```

Haiku is used here for its speed and low cost — it's a fraction of Sonnet's price and fast enough that the user doesn't notice the extra round-trip. The extracted content comes back to the main model as a concise answer rather than raw page content.

## Putting It Together

The `call` function composes all of the above:

```typescript
export const WebFetchTool: Tool<WebFetchInput> = {
  name: 'WebFetch',
  description: 'Fetch and extract content from a URL',
  inputSchema,

  async call(input, context) {
    const { url, prompt } = input
    const start = Date.now()

    // 1. Validate URL
    const validation = validateURL(url)
    if (!validation.valid) {
      return { error: `Invalid URL: ${validation.reason}` }
    }

    // 2. Check LRU cache
    const cached = URL_CACHE.get(url)
    if (cached) {
      const result = await applyPromptToContent(prompt, cached.content, context.signal)
      return {
        url, code: cached.code, codeText: cached.codeText,
        bytes: cached.bytes, durationMs: Date.now() - start, result,
      }
    }

    // 3. Upgrade to HTTPS
    const fetchUrl = upgradeToHTTPS(url)

    // 4. Fetch with redirect control
    const fetchResult = await fetchWithPermittedRedirects(fetchUrl, context.signal)

    // 5. Handle cross-host redirect
    if ('type' in fetchResult && fetchResult.type === 'redirect') {
      const statusText = fetchResult.statusCode === 301 ? 'Moved Permanently' : 'Redirect'
      const message = [
        'REDIRECT DETECTED: The URL redirects to a different host.',
        `Original URL: ${fetchResult.originalUrl}`,
        `Redirect URL: ${fetchResult.redirectUrl}`,
        `Status: ${fetchResult.statusCode} ${statusText}`,
        '',
        `To fetch this content, use WebFetch with url: "${fetchResult.redirectUrl}"`,
      ].join('\n')

      return {
        url, code: fetchResult.statusCode, codeText: statusText,
        bytes: Buffer.byteLength(message), durationMs: Date.now() - start,
        result: message,
      }
    }

    // 6. Convert HTML → Markdown
    const { response } = fetchResult
    const rawBuffer = Buffer.from(response.data)
    const contentType = response.headers['content-type'] ?? ''

    let content: string
    if (contentType.includes('text/html')) {
      content = await htmlToMarkdown(rawBuffer.toString('utf-8'))
    } else {
      content = rawBuffer.toString('utf-8')
    }

    // 7. Cache the result
    URL_CACHE.set(url, {
      content, bytes: rawBuffer.length,
      code: response.status, codeText: response.statusText, contentType,
    })

    // 8. Apply prompt to extract relevant content
    const result = await applyPromptToContent(prompt, content, context.signal)

    return {
      url, code: response.status, codeText: response.statusText,
      bytes: rawBuffer.length, durationMs: Date.now() - start, result,
    }
  },

  mapToToolResult(output, toolUseId) {
    return {
      tool_use_id: toolUseId,
      type: 'tool_result',
      content: output.result,
    }
  },
}
```

## Never Generate URLs

One rule applies unconditionally to `WebFetchTool` use: the model must never generate a URL from its own knowledge and pass it to the tool. The tool is for fetching pages at URLs the user provided — in their message, in their code, in a file the assistant read. A model-generated URL for a documentation page it "remembers" might be stale, incorrect, or point to a different page than expected.

This constraint is in the system prompt: "You must never generate or guess URLs for the user unless you are confident the URL is correct." When a user asks "how do I use the Zod `refine` method?", the model should answer from training data or ask the user to provide a URL — not silently construct `https://zod.dev/docs/api#refine` and fetch it.

## Testing It

Register the tool and test:

```
bun run src/cli.ts "fetch https://bun.sh/docs/api/http and explain how to create an HTTP server"
```

The model issues a `WebFetch` call. The tool fetches the page, converts the HTML to Markdown, runs it through Haiku with the prompt "explain how to create an HTTP server", and returns the extracted answer. The main model receives clean, relevant documentation content — not 800 KB of raw HTML with nav menus, footers, and cookie banners mixed in.

On the second call to the same URL within 15 minutes, the LRU cache serves the Markdown content instantly, skipping the HTTP round-trip entirely. The summarization still runs (it's cheap and fast), but the network cost disappears.
