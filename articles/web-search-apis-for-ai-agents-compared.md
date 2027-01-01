# Web Search APIs for AI Agents Compared: Exa, Tavily, Perplexity

> Exa, Tavily, Perplexity, Brave and SearXNG APIs compared for AI agents as of December 2026: endpoints, pricing, extraction tools and rate limits (CSV).

Published: 2026-12-29
Fact-checked against sources: 2026-12-29
Tags: agent-tools, web-indexing
Canonical: https://plainreference.com/articles/web-search-apis-for-ai-agents-compared/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

Web search APIs for AI agents differ mainly in what they hand back to the model and how they bill for it. As of December 2026, Exa, Tavily, Perplexity's Search API, Brave Search API and self-hosted SearXNG all expose HTTP endpoints, but they split across neural-ranked results, extracted page text, crawl and research tools, and summarized answers. The vendor-by-vendor matrix is downloadable as CSV and JSON.

## What to compare first: result shape and extraction

For an agent, the useful comparison is not only price per request but what each response contains. Exa's `/search` returns ranked web results with page content, `contents.highlights` returns excerpts sized to each result's relevance, and `/contents` returns full text, highlights, summaries or schema-shaped JSON for known URLs. Tavily returns clean, ranked and scored results with query-relevant chunks; its Search, Extract, Map, Crawl and Research endpoints cover search, known URLs, site structure and cited reports. Perplexity's Search API returns `results[]` with title, URL, a query-relevant `snippet` trimmed to `max_tokens_per_page`, and dates when known; it does not call a model or write an answer. Brave's Search plan returns complete search results with additional LLM context optimized for AI, and its `/llm/context` endpoint returns the best passages from ranked pages in one call. SearXNG's HTTP API returns JSON, CSV or RSS results from configured external engines, with no commercial extract or research endpoint documented on its API page.

## Exa: neural search, contents and snapshot

Exa's API is served at `https://api.exa.ai` and authenticates with `Authorization: Bearer $EXA_API_KEY` or `x-api-key`. Official SDKs are `exa-py` and `exa-js`, and tool-using agents can call the hosted MCP server at `https://mcp.exa.ai/mcp`. `POST /search` defaults to the `auto` type, which mixes neural and keyword retrieval so a query can be a full question or a few keywords. Other search types are `lite`, `deep-lite`, `deep` and `deep-reasoning`, with legacy `instant` and `fast` types; default results are 10, `numResults` goes up to 100, and search does not support pagination, so collecting more results means running narrower searches and merging them.

On pricing, Exa charges per request with prepaid credits. Search `lite` and `instant` are $4 per 1k requests, `auto` and `fast` are $7 per 1k, each result above 10 adds $1 per 1k results, and AI page summaries add $1 per 1k pages. Contents costs $1 per 1k pages per content type; Answer is $5 per 1k, Monitors $2 per 1k, Deep Search `deep-lite` and `deep` $12 per 1k, and `deep-reasoning` $15 per 1k. Agent fixed efforts run from $0.012 (`minimal`) to $1.00 (`xhigh`) per request; metered `auto` caps at $5 and `ultra` at $20, with Agent Compute Units priced at $0.10 per ACU and search tool calls at $0.005.

The Starter plan gives $10 in credits (up to 2,500 Lite searches) the day you sign up and resets to $10 on the first of every month. The Developer plan is pay-as-you-go prepaid credits with no subscription or minimum spend. Growth adds Zero Data Retention, 50 QPS and a DPA; Enterprise offers custom rate limits and up to 1,000 results per search. Snapshot lets `/search` or `/contents` pin to a stored page version with `snapshotAsOf`, costs the same as a `lite` or `auto` search or any Contents request, and is available on Developer, Growth and Enterprise but not Starter.

## Tavily: credit-based search, extract, crawl and research

Tavily's REST API sits at `https://api.tavily.com` with POST endpoints `/search`, `/extract`, `/map`, `/crawl` and `/research`, plus usage and logs endpoints. Keyless access uses the header `X-Tavily-Access-Mode: keyless`; a remote MCP server is at `https://mcp.tavily.com/mcp/` with OAuth 2.0 supported, and Python and JavaScript SDKs are documented.

Tavily Search accepts `search_depth` of `advanced`, `basic`, `fast` or `ultra-fast`, `topic` of `general` or `news`, `max_results`, `chunks_per_source`, `include_answer` and `include_raw_content`. Extract handles one URL or a batch up to 20 URLs, Map traverses sites like a graph, Crawl combines mapping and extraction, and Research runs multiple searches, analyzes sources and generates a cited report using `model=mini` or `model=pro`.

Tavily bills in credits. The Researcher plan is free with 1,000 credits/month and no credit card required; Project is $30/month for 4,000 credits ($0.0075 per credit), Bootstrap $100 for 15,000 credits ($0.0067), Startup $220 for 38,000 credits ($0.0058), Growth $500 for 100,000 credits ($0.005), pay-as-you-go $0.008 per credit, and Enterprise is custom. Search costs 1 credit for `basic`, `fast` or `ultra-fast` and 2 credits for `advanced`; Extract costs 1 credit per 5 successful URLs (basic) or 2 credits per 5 (advanced); Map costs 1 credit per 10 pages or 2 credits with instructions; Crawl costs mapping plus extraction; Research runs from 4 to 110 credits with `mini` and 15 to 250 credits with `pro`.

Rate limits vary by organization plan: Researcher free is 100 requests per minute; pay-as-you-go and Project/Bootstrap/Startup are 1,000 RPM; Growth and Scale are 1,500 RPM; Enterprise is custom. Endpoint caps apply on every plan: `/crawl` and `/map` at 100 RPM and `/research` at 20 RPM, while the usage endpoint allows 10 requests per 10 minutes. Exceeding a limit returns 429 with a `Retry-After` header; on non-paying plans a search that sets `max_age_hours` is served under a flex tier and can return 434 Flex tier capacity exceeded when live fetching is unavailable. Keyless access is free and rate-limited for Search and Extract, with responses identical to keyed responses; crawl, map and research need an API key. Failed URL extractions and failed map requests are not charged.

## Perplexity Search API: ranked snippets and Fast Search

Perplexity's Search API is `POST https://api.perplexity.ai/search` with `Authorization: Bearer $PERPLEXITY_API_KEY`. A request returns ranked results with title, URL, snippet, `date` and `last_updated` when known. It does not call a model and does not write an answer; for a cited answer, the docs point to the Agent API. `query` accepts one query or an array of up to five queries, each 1 to 8192 bytes in UTF-8. `search_type` is `web` (default), `fast` or `people`; `max_results` is 1 to 20 for web and fast and 1 to 50 for people, default 10.

The request controls include `max_tokens_per_page` (1 to 1,000,000, which trims snippets at the same price), `search_domain_filter` (up to 200 entries), `search_language_filter` (up to 20 ISO 639-1 codes), `search_recency_filter` (`hour`, `day`, `week`, `month` or `year`), publication and last-updated date windows in `MM/DD/YYYY`, `country`, `latitude` and `longitude`, and `snapshot_as_of` (RFC 3339 time with a time zone, up to 365 days ago). `snapshot_as_of` cannot be combined with the recency or date filters or `search_type: "people"`. A query array above 5 returns HTTP 400 `invalid_request`, and invalid and rate-limited requests are not billed.

Search API pricing is $5.00 per 1k requests and Fast Search is $1.00 per 1k requests. Billing is per successful `POST /search` request, not per query, so a successful request with five queries is one billing unit; invalid, rate-limited and upstream-failure requests are not billed, and there are no token charges. Agent API `web_search` costs $0.0025 per invocation ($2.50 per 1k) for standard search and $0.001 ($1.00 per 1k) for Fast Search; `fetch_url` costs $0.0005 per invocation; the Context API costs $1.00 per 1k fetched URLs ($0.001 per URL); Monitor Search costs $0.001 per succeeded run. Search API rate limits are 50 query units per second at every usage tier, and a request with five queries consumes five units while remaining one billable request. `snapshot_as_of` searches and Context API snapshot requests have separate limits of 50 requests in total across tiers 0 to 5.

## Brave Search API: independent index and LLM Context

Brave's endpoints sit under `https://api.search.brave.com/res/v1`, including `/web/search`, `/images/search`, `/news/search`, `/videos/search` and `/llm/context`, authenticated with the `X-Subscription-Token` header. The Search plan returns complete search results (URLs, text, news, images and more) with additional LLM context optimized for AI. Its LLM Context endpoint returns the best passages from ranked pages in one call, covering text, tables, code, JSON, forum threads and video captions. You can set a token budget from 1k to ~33k tokens, pick a strict, balanced or lenient threshold, filter to the last 24 hours, and every source carries a URL and timestamp. Goggles re-rank results and define custom domain sets, extra snippets allow up to five more per result, and schema-enriched metadata is available. The Answers plan returns grounded summarized answers with citations, streaming and OpenAI SDK compatibility.

Brave bills with prepaid credits and no subscription. The Search plan is $5 per 1,000 requests and includes $5 in free credits every month; the Answers plan is $4 per 1,000 requests plus $5 per million input/output tokens and includes $5 in free credits every month; Enterprise offers custom terms, capacity and endpoints. The page banner also advertises up to $20 in free calls every month. Capacity is 50 queries per second for Search and 2 queries per second for Answers, and credits are applied automatically to the account. Brave states that every query is answered from its own independent index with no fallback to Google or Bing.

## SearXNG: self-hosted metasearch with an HTTP API

SearXNG supports a simple HTTP API with GET and POST on `/` and `/search`; GET passes parameters as URL query parameters and POST passes them as form data (`application/x-www-form-urlencoded`). To consume results as JSON, CSV or RSS you set the `format` parameter, and that format must be enabled in `settings.yml` under `search`; requesting an unset format returns 403 Forbidden. The API page describes no API key, no per-request price, no free credit or paid plan tier, and no commercial extract, crawl, map or research endpoint. Instance operators configure search formats and engine settings, and many public instances disable json, csv and rss formats.

Parameters include `q` (required), `categories`, `language`, `pageno` (default 1), `time_range` (`day`, `month` or `year`), `format` (`json`, `csv` or `rss`) and `safesearch` (`0`, `1` or `2`). The query string is passed to external search services and SearXNG supports the syntax of each search service; `time_range` works only for engines that support it. The pages fetched publish no global rate limit; instance operators configure search formats and engine settings.

## How agents call these APIs

Hermes Agent's Web Search & Extract page lists Firecrawl (default), SearXNG, Brave Search, DDGS, Exa, Parallel, Tavily, Perplexity, Keenable, xAI and OpenAI Native as selectable backends for its `web_search` and `web_extract` tools. It also rotates keyless free tiers across Exa, Parallel, Firecrawl and Keenable when no credentials are configured, retrying the next vendor on a refused or rate-limited request. Exa, Tavily and Perplexity each publish hosted MCP servers and official SDKs; Perplexity documents registering its Search API as a function tool inside the OpenAI Responses API, Anthropic Messages API and Google Gemini SDKs. The protocol wiring is covered in [What is the Model Context Protocol (MCP)?](https://plainreference.com/articles/what-is-model-context-protocol-mcp/) and the client paths in [MCP Client Configuration Matrix](https://plainreference.com/articles/mcp-client-config-matrix/). For crawler controls and how AI search engines cite pages, see [AI Crawler User-Agents and robots.txt Controls Matrix](https://plainreference.com/articles/ai-crawler-user-agents-robots-matrix/) and [How AI Search Engines Index and Cite Pages](https://plainreference.com/articles/how-ai-search-engines-index-and-cite-pages/).

## Pricing and limits to check before choosing

The comparison matrix below summarizes the documented pricing units and free tiers as of December 2026.

| Provider | Search price | Free tier | Search rate limit |
| --- | --- | --- | --- |
| Exa | $4 per 1k (`lite`/`instant`), $7 per 1k (`auto`/`fast`); $1 per 1k extra results beyond 10 | Starter $10 credits/month (up to 2,500 Lite searches) | 50 QPS on Growth; Enterprise custom |
| Tavily | 1 credit per basic/fast/ultra-fast search; 2 credits per advanced | 1,000 credits/month free | 100 RPM free; 1,000 RPM paid; 1,500 RPM Growth |
| Perplexity Search API | $5 per 1k standard; $1 per 1k Fast Search | No monthly free credit amount stated on the pricing page | 50 query units/sec at every tier |
| Brave Search API | $5 per 1k requests; Answers $4 per 1k plus $5 per million tokens | $5 monthly credits for Search and Answers | 50 queries/sec (Search); 2 queries/sec (Answers) |
| SearXNG | No per-request price published (self-hosted) | No credit or paid tier listed | No global rate limit published |

- Exa's Starter plan does not include Snapshot; Snapshot lookback varies by plan, and Zero Data Retention and a DPA need Growth or Enterprise.
- Tavily's crawl, map and research endpoints need an API key, and non-paying plans can return 434 Flex tier capacity exceeded for live requests with `max_age_hours` under load.
- Perplexity's Search API takes queries, not URLs, has no parameter to fetch a page live or control cache age, and is billed per successful request rather than per query.
- Brave's Answers plan capacity is 2 queries per second, and custom capacity or endpoints require Enterprise terms.
- SearXNG requests for an unset format return 403 Forbidden, and many public instances disable json, csv and rss formats.

Download the full table as [CSV](https://plainreference.com/data/web-search-api-matrix-2026-12.csv) or [JSON](https://plainreference.com/data/web-search-api-matrix-2026-12.json), with endpoints, authentication, capabilities, pricing, free tiers, rate limits, documented limits, primary source URLs and a verified date of December 2026.

## Machine-readable data

- [web-search-api-matrix-2026-12.csv](https://plainreference.com/data/web-search-api-matrix-2026-12.csv) (text/csv, 5 rows, 11323 bytes, sha256:35d2e3c814a032b827a834b33346700dfd704fa6d8fbf92c9d6e5347ef6714b5)
- [web-search-api-matrix-2026-12.json](https://plainreference.com/data/web-search-api-matrix-2026-12.json) (application/json, 12898 bytes, sha256:36091c4b601a867e54cd5d7aac9cb463112fb592bc9bac0e7ea5d437188640ee)

## Sources

1. [Exa docs: Pricing](https://exa.ai/pricing.md)
2. [Exa docs: Search API quickstart](https://exa.ai/docs/search/quickstart.md)
3. [Exa docs: Contents API quickstart](https://exa.ai/docs/contents/quickstart.md)
4. [Exa docs: Snapshot](https://exa.ai/docs/search/snapshot.md)
5. [Exa docs: Agent quickstart](https://exa.ai/docs/agent/quickstart.md)
6. [Exa product page: Search](https://exa.ai/products/search.md)
7. [Exa product page: Contents](https://exa.ai/products/contents.md)
8. [Exa product page: Agent](https://exa.ai/products/agent.md)
9. [Tavily docs index](https://docs.tavily.com/llms.txt)
10. [Tavily docs: Credits & Pricing](https://docs.tavily.com/documentation/api-credits.md)
11. [Tavily docs: Rate Limits](https://docs.tavily.com/documentation/rate-limits.md)
12. [Tavily docs: Try Tavily Without an API Key](https://docs.tavily.com/documentation/keyless.md)
13. [Tavily docs: Search endpoint](https://docs.tavily.com/documentation/api-reference/endpoint/search.md)
14. [Tavily docs: Extract endpoint](https://docs.tavily.com/documentation/api-reference/endpoint/extract.md)
15. [Tavily docs: Map endpoint](https://docs.tavily.com/documentation/api-reference/endpoint/map.md)
16. [Tavily docs: Crawl endpoint](https://docs.tavily.com/documentation/api-reference/endpoint/crawl.md)
17. [Tavily docs: Research endpoint](https://docs.tavily.com/documentation/api-reference/endpoint/research.md)
18. [Perplexity docs: Pricing](https://docs.perplexity.ai/docs/getting-started/pricing.md)
19. [Perplexity docs: How Search Works](https://docs.perplexity.ai/docs/search/overview.md)
20. [Perplexity docs: Search API quickstart](https://docs.perplexity.ai/docs/search/quickstart.md)
21. [Perplexity docs: Fast Search](https://docs.perplexity.ai/docs/search/fast-search.md)
22. [Perplexity docs: Rate Limits & Usage Tiers](https://docs.perplexity.ai/docs/admin/rate-limits-usage-tiers.md)
23. [Perplexity docs: Agent API web search tool](https://docs.perplexity.ai/docs/agent-api/tools/web-search.md)
24. [Brave Search API plans and endpoints](https://brave.com/search/api/)
25. [SearXNG docs: Search API](https://docs.searxng.org/dev/search_api.html)
26. [SearXNG docs: Search syntax](https://docs.searxng.org/user/search-syntax.html)
27. [Hermes Agent docs: Web Search & Extract](https://hermesagent.com/docs/user-guide/features/web-search.md)

## Cite this page

PlainReference. "Web Search APIs for AI Agents Compared: Exa, Tavily, Perplexity." Published 2026-12-29. https://plainreference.com/articles/web-search-apis-for-ai-agents-compared/
