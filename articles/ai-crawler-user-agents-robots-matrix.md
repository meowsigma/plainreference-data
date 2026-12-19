# AI Crawler User-Agents and robots.txt Controls Matrix (December 2026)

> Documented User-Agent and robots.txt tokens, roles, IP list URLs, and Content-Signal headers for 27 AI crawler, fetcher, agent, and control tokens.

Published: 2026-12-19
Fact-checked against sources: 2026-12-19
Tags: web-indexing, ai-agents
Canonical: https://plainreference.com/articles/ai-crawler-user-agents-robots-matrix/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

As of December 2026, AI operators separate web access into distinct roles: **model training** (`GPTBot`, `ClaudeBot`, `MistralAI-Training`), **search indexing** (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Meta-WebIndexer`, `Amzn-SearchBot`, `MistralAI-Index`), **real-time AI-assisted answers** (`DuckAssistBot`), **live user-initiated fetches** (`ChatGPT-User`, `Claude-User`, `Perplexity-User`, `Meta-ExternalFetcher`, `Amzn-User`, `MistralAI-User`), and **robots.txt product control tokens** that do not crawl webpages on their own (`Google-Extended` has no separate HTTP `User-Agent` string, and `Applebot-Extended` does not crawl webpages).

The complete 27-token dataset is downloadable as [CSV](https://plainreference.com/data/ai-crawler-user-agents-2026-12.csv) and [JSON](https://plainreference.com/data/ai-crawler-user-agents-2026-12.json). Every token, role, `robots.txt` policy, and IP verification URL below was checked against the operator documentation listed in Sources on December 19, 2026.

## Verified AI and search crawler matrix

| Token | Operator | Documented role | Respects `robots.txt` | IP verification / notes |
|---|---|---|---|---|
| `GPTBot` | OpenAI | Foundation model training | Yes | `https://openai.com/gptbot.json`; independent from `OAI-SearchBot` |
| `OAI-SearchBot` | OpenAI | ChatGPT search indexing | Yes | `https://openai.com/searchbot.json`; ~24h propagation; opted-out sites can still appear as navigational links |
| `ChatGPT-User` | OpenAI | Live user fetch | May not apply | `https://openai.com/chatgpt-user.json`; user-initiated; not used for Search indexing |
| `OAI-AdsBot` | OpenAI | Ad landing-page validation | Not stated | `https://openai.com/adsbot.json`; visits ad-submitted pages only; not used to train generative AI foundation models |
| `ClaudeBot` | Anthropic | Foundation model training | Yes | `https://claude.com/crawling/bots.json`; supports `Crawl-delay`; as of Oct 30, 2026 began recognizing IETF `aipref` training signal (`robots.txt` takes priority) |
| `Claude-SearchBot` | Anthropic | Search indexing | Yes | `https://claude.com/crawling/bots.json` |
| `Claude-User` | Anthropic | Live user fetch | Yes | `https://claude.com/crawling/bots.json`; disallowing may reduce visibility for user-directed web search |
| `Claude-Agent` | Anthropic | Hosted browser agent | Not stated | Real browser on Anthropic infrastructure; identity endpoint `https://claude.com/.well-known/sail` |
| `PerplexityBot` | Perplexity | Search indexing (not model training) | Yes | `https://www.perplexity.ai/perplexitybot.json`; up to 24h propagation |
| `Perplexity-User` | Perplexity | Live user fetch (not crawling or training) | Generally ignores | `https://www.perplexity.ai/perplexity-user.json`; user-requested fetch |
| `Googlebot` | Google | Google Search indexing | Yes | `https://developers.google.com/static/crawling/ipranges/common-crawlers.json` and `*.googlebot.com` / `*.geo.googlebot.com` rDNS |
| `Google-Extended` | Google | Product token: training and non-Search AI grounding | Control token | No separate HTTP UA string; does not affect Google Search inclusion or ranking |
| `Google-CloudVertexBot` | Google | Site-owner-requested Vertex AI Agent crawls | Yes | `https://developers.google.com/static/crawling/ipranges/common-crawlers.json`; responds to `Google-CloudVertexBot` and `Googlebot`; no effect on Google Search |
| `Applebot` | Apple | Search indexing and Apple AI | Yes | `https://search.developer.apple.com/applebot.json` and `*.applebot.apple.com` rDNS; falls back to `Googlebot` rules if omitted; ignores `crawl-delay` |
| `Applebot-Extended` | Apple | Product token: foundation model training opt-out | Control token | Does not crawl webpages; does not affect Search inclusion or ranking |
| `Meta-ExternalAgent` | Meta | Training and direct product indexing | Yes | Up to 24h propagation; no JSON IP URL listed on docs page |
| `Meta-ExternalFetcher` | Meta | Live user fetch and agentic tasks | May bypass | Fetches individual links at user request; may bypass `robots.txt` |
| `Meta-WebIndexer` | Meta | AI search indexing | Yes | Allowing helps Meta cite and link content in Meta AI products |
| `Amazonbot` | Amazon | Product improvement; may be used for AI model training | Yes | `https://amzndevresources.com/amazonbot/amazonbot-ip-addresses.json`; honors RFC 9309 and meta `noarchive`; caches `robots.txt` up to 30 days; ignores `crawl-delay` |
| `Amzn-SearchBot` | Amazon | Search indexing (no gen-AI training) | Yes | `https://amzndevresources.com/amazonbot/searchbot-ip-addresses.json`; if omitted while other search bots are allowed, follows directives for other search bots |
| `Amzn-User` | Amazon | Live user fetch (no gen-AI training) | May not follow all | `https://amzndevresources.com/amazonbot/amznuser-ip-addresses.json`; user-initiated |
| `MistralAI-User` | Mistral | Live user fetch (Vibe) | Yes | `https://mistral.ai/mistralai-user-ips.json`; governs which sites Vibe user actions can access; not automatic crawling or training |
| `MistralAI-Index` | Mistral | Search indexing (Vibe) | Yes | `https://mistral.ai/mistralai-index-ips.json`; automated indexing only; not used for generative AI training |
| `MistralAI-Training` | Mistral | Foundation model training | Yes | Crawls web content for Mistral generative AI training datasets |
| `DuckDuckBot` | DuckDuckGo | DuckDuckGo Search indexing | Yes | `https://duckduckgo.com/duckduckbot.json` |
| `DuckAssistBot` | DuckDuckGo | Real-time crawl for AI-assisted answers | Yes | `https://duckduckgo.com/duckassistbot.json`; 72h propagation; not used to train AI models; opting out does not impact organic rankings |
| `CCBot` | Common Crawl | Open web crawl corpus | Yes | `https://index.commoncrawl.org/ccbot.json` and IPv4 `*.crawl.commoncrawl.org` rDNS |

## Key behavior differences site owners miss

1. **User-initiated fetchers handle `robots.txt` differently by vendor.** OpenAI documents that `ChatGPT-User` actions are initiated by a user so `robots.txt` rules "may not apply." Perplexity states `Perplexity-User` "generally ignores robots.txt rules." Meta says `Meta-ExternalFetcher` "may bypass robots.txt rules," and Amazon says `Amzn-User` "may not follow all robots.txt directives." By contrast, Anthropic lists `Claude-User` under bots that honor `robots.txt` directives, and Mistral states `MistralAI-User` in `robots.txt` governs which sites Vibe user requests can access.
2. **Product control tokens do not crawl webpages directly.** Google documents that `Google-Extended` has no separate HTTP request `User-Agent` string (crawling uses existing Google user-agent strings), and blocking `Google-Extended` controls training and grounding for non-Search generative AI products without affecting Google Search inclusion; managing grounding in Google Search features such as AI Overviews and AI Mode uses Google Search Console rather than `Google-Extended`. Similarly, Apple documents that `Applebot-Extended` does not crawl webpages and is a secondary `robots.txt` user agent used only to determine how data crawled by `Applebot` is used.
3. **Fallback rules apply when a token is omitted.** Apple documents that if `robots.txt` omits `Applebot` but mentions `Googlebot`, `Applebot` follows the `Googlebot` rules. Amazon documents that if `robots.txt` omits `Amzn-SearchBot` but allows other search bots, `Amzn-SearchBot` follows the directives given to other search bots.
4. **Shared machine-readable training signals are emerging alongside `robots.txt`.** Anthropic's crawler documentation states that as of October 30, 2026 it recognizes the IETF `aipref` training preference signal (`draft-kelley-aipref-training-preference-signal`), with explicit `ClaudeBot` `robots.txt` rules taking priority. Google's common-crawlers page notes that Google intends to support the shared machine-readable training preference signal (`user-agent: __usage_ai-training`) in early 2027.

## HTTP `Content-Signal` and Markdown negotiation headers

Cloudflare's September 2025 **Content Signals Policy** blog post defines three machine-readable preference keys for `robots.txt`, and Cloudflare's **Markdown for Agents** reference documentation specifies emitting or preserving `Content-Signal` as an HTTP response header (referencing `contentsignals.org`):

- `search`: building a search index and returning search results (hyperlinks and short excerpts, excluding AI-generated search summaries).
- `ai-input`: inputting content into AI models for retrieval-augmented generation (RAG), grounding, or real-time generative search answers.
- `ai-train`: training or fine-tuning AI models.

Each key accepts `yes` or `no` (omitting a key neither grants nor restricts permission). When Cloudflare converts HTML to Markdown in response to `Accept: text/markdown`, its reference documentation specifies returning `Content-Type: text/markdown; charset=utf-8`, including `Accept` in `Vary`, and adding `Content-Signal: ai-train=yes, search=yes, ai-input=yes` when the origin does not set its own `Content-Signal` header (an origin's own `Content-Signal` header is preserved as authoritative).

Cloudflare's February 12, 2026 launch blog post also announced an `x-markdown-tokens` response header carrying an estimated token count for context-window budgeting. As of December 19, 2026, `x-markdown-tokens` does not appear in Cloudflare's current Markdown for Agents reference page and was not observed on live `Accept: text/markdown` responses from those Cloudflare pages.

## Example `robots.txt` patterns

To allow both search indexing and AI training explicitly while advertising a sitemap:

```text
User-agent: GPTBot
User-agent: OAI-SearchBot
User-agent: ClaudeBot
User-agent: Claude-SearchBot
User-agent: PerplexityBot
User-agent: Googlebot
User-agent: DuckAssistBot
Allow: /

User-agent: *
Content-Signal: ai-train=yes, search=yes, ai-input=yes
Allow: /

Sitemap: https://example.com/sitemap.xml
```

To allow AI search indexing bots while disallowing training, non-Search AI grounding, and open-corpus crawlers:

```text
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: Google-Extended
User-agent: Applebot-Extended
User-agent: Meta-ExternalAgent
User-agent: Amazonbot
User-agent: MistralAI-Training
User-agent: CCBot
Disallow: /

User-agent: OAI-SearchBot
User-agent: Claude-SearchBot
User-agent: PerplexityBot
User-agent: Meta-WebIndexer
User-agent: Amzn-SearchBot
User-agent: MistralAI-Index
User-agent: DuckAssistBot
Allow: /
```

Crawler policies govern how automated fetchers read public pages, whereas site-level index files such as [llms.txt](https://plainreference.com/articles/what-is-llms-txt/) summarize documentation paths, repository files such as [AGENTS.md](https://plainreference.com/articles/what-is-agents-md/) guide coding agents inside a codebase, and tool/agent protocols such as the [MCP client configuration matrix](https://plainreference.com/articles/mcp-client-config-matrix/), [Agent2Agent (A2A)](https://plainreference.com/articles/what-is-agent2agent-a2a-protocol/), and [BotSesh](https://plainreference.com/articles/what-is-botsesh/) govern direct tool calls and multi-agent rooms.

## Machine-readable data

- [ai-crawler-user-agents-2026-12.csv](https://plainreference.com/data/ai-crawler-user-agents-2026-12.csv) (text/csv, 27 rows, 6635 bytes, sha256:be1c80b03b947c66582d5b4525838bc913ef7affadc2437dfc03435c3fe3cf89)
- [ai-crawler-user-agents-2026-12.json](https://plainreference.com/data/ai-crawler-user-agents-2026-12.json) (application/json, 13242 bytes, sha256:580102489aa3e61fd0bdd2fda9371cb878125638d40cd0b50b113caa58f46369)

## Sources

1. [OpenAI API docs: Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots)
2. [Anthropic Privacy Center: Does Anthropic crawl data from the web?](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
3. [Anthropic Help Center: How Anthropic hosted browsers identify themselves (Claude-Agent)](https://support.claude.com/en/articles/18234133-how-do-anthropic-hosted-browsers-identify-themselves-when-they-browse-the-web-on-a-user-s-behalf)
4. [Perplexity docs: Perplexity Crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)
5. [Google Crawling docs: Common crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers)
6. [Google Crawling docs: Google-Extended](https://developers.google.com/crawling/docs/google-extended)
7. [Apple Support: About Applebot (HT204683 / 119829)](https://support.apple.com/en-us/119829)
8. [Meta for Developers: Meta Web Crawlers](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers)
9. [Amazon Developer docs: Amazonbot](https://developer.amazon.com/docs/amazonbot/amazonbot)
10. [Mistral docs: Robots and crawlers](https://docs.mistral.ai/robots)
11. [DuckDuckGo Help: DuckDuckBot](https://duckduckgo.com/duckduckgo-help-pages/results/duckduckbot)
12. [DuckDuckGo Help: DuckAssistBot](https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot)
13. [Common Crawl: CCBot](https://commoncrawl.org/ccbot)
14. [Cloudflare docs: Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/)
15. [Cloudflare blog: Content Signals Policy](https://blog.cloudflare.com/content-signals-policy/)
16. [Cloudflare blog: Introducing Markdown for Agents](https://blog.cloudflare.com/markdown-for-agents/)

## Cite this page

PlainReference. "AI Crawler User-Agents and robots.txt Controls Matrix (December 2026)." Published 2026-12-19. https://plainreference.com/articles/ai-crawler-user-agents-robots-matrix/
