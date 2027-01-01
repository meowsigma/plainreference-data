# HTTP Markdown Negotiation and Content-Signal Headers for AI Agents

> How docs sites return Markdown at HTML URLs for Accept: text/markdown, what q-values and Vary decide, and what Content-Signal headers mean.

Published: 2026-12-27
Fact-checked against sources: 2026-12-27
Tags: web-indexing, dev-tools
Canonical: https://plainreference.com/articles/http-markdown-negotiation-content-signal-headers/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

As of December 27, 2026, a growing set of documentation sites answer `Accept: text/markdown` at their normal HTML URLs with Markdown bodies instead of HTML. Cloudflare implements this as Markdown for Agents and attaches a `Content-Signal` header to converted responses, while the IETF AI Preferences working group is drafting a different vocabulary and a differently named `Content-Usage` header. A live probe of 31 documentation pages that day found 20 returning Markdown and 11 returning HTML.

## What `Accept: text/markdown` negotiation does

RFC 9110 defines proactive content negotiation: the client sends an `Accept` header listing media ranges with optional `q` weights, and the server picks one of its available representations. A missing `q` parameter means a weight of 1; `q=0` means not acceptable; and senders must not emit more than three digits after the decimal point. If a request has no `Accept` header, it implies no preference, and if a header matches nothing the origin can either return a 406 or ignore the header and treat the request as unnegotiated. In the December 27 probes, none of the 31 pages returned 406: 10 pages that did not support Markdown returned HTML with HTTP 200, and React Docs returned HTTP 404 HTML.

Sites implement the Markdown variant at the same URL, changing only the response representation. Cloudflare's Markdown for Agents documentation says an enabled zone detects `Accept` with `text/markdown` as an option, fetches the original HTML from the origin, and converts it on the fly. The reference page says conversion works only from HTML and is limited to 6 MiB (6,291,456 bytes) of decompressed HTML after decompression, not to the compressed size. Mintlify's Markdown export documentation says clients can send `Accept: text/markdown` or `Accept: text/plain` to any page URL, and that Mintlify serves Markdown at a page's regular URL to a list of recognized AI agents unless the request's `Accept` prefers HTML. For unrecognized tools, Mintlify adds a response `Link` header entry such as `Link: </docs/quickstart.md>; rel="alternate"; type="text/markdown"`.

Cloudflare's converted response changes several headers. Its documentation says `Content-Type` becomes `text/markdown; charset=utf-8`, `Vary` includes `Accept` so caches store separate Markdown and HTML variants, `Content-Length` is removed because the response is streamed, and `Content-Encoding`, `Content-Range`, `Transfer-Encoding`, `ETag` and `Last-Modified` are removed because they describe the original body. `ETag` and `Last-Modified` are dropped because conditional requests (`If-None-Match`, `If-Modified-Since`) cannot be honored for converted responses. Security and caching headers survive conversion, including `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `Set-Cookie`, CORS headers, `Cache-Control`, `Expires` and `Age`.

### What the q-values showed

The December 27 probe ran eight `Accept` variants against three Cloudflare properties. On developers.cloudflare.com and blog.cloudflare.com, a request listing `text/html, text/markdown` (equal default weights, HTML first) returned HTML, while `text/markdown, text/html` returned Markdown. On those two properties, `text/html;q=0.9, text/markdown;q=0.8` returned HTML and `text/html;q=0.8, text/markdown;q=0.9` returned Markdown. `text/markdown;q=0`, `*/*` and `application/json` each returned HTML there.

www.cloudflare.com behaved differently on equal-weight ties: it returned Markdown for both `text/html, text/markdown` and `text/markdown, text/html`, and returned HTML when the HTML weight was higher (`text/html;q=0.9, text/markdown;q=0.8`). It also returned Markdown for `text/html;q=0.8, text/markdown;q=0.9`, `text/markdown`, `text/markdown, text/html` and `text/html, text/markdown`, and HTML for `*/*`, `text/markdown;q=0` and `application/json`.

The documented Cloudflare phrasing is that a client adds `Accept` with `text/markdown` as one of the options, so a client should not assume that merely including `text/markdown` wins: ordering and `q` weights matter on docs.cloudflare.com and blog.cloudflare.com, as observed above.

### How `Vary` tracked those responses

On Cloudflare's docs, blog and home page, Markdown responses included `Accept` in `Vary` (docs and blog sent `accept-encoding, accept`; www.cloudflare.com sent `Accept, accept-encoding`). HTML responses from those same URLs omitted `Accept` from `Vary` when the request did not mention `text/markdown` (for example `text/html` alone, `*/*` or `application/json` each returned HTML with `accept-encoding` only). When a request did include `text/markdown` but HTML won on `q` weight or ordering, `Vary` still included `Accept`. The probe dataset records the `Vary` value for every row.

That matters because RFC 9110 says a `Vary` field lists the request header fields that influenced representation selection, and cache recipients must not reuse a response for a later request unless the listed fields match the original request. Cloudflare's documentation states `Vary` includes `Accept` so caches keep the Markdown and HTML variants separate. Mintlify's Markdown response sends `Vary: accept, accept-encoding, User-Agent`, matching its documented behavior of varying on recognized agent user agents as well as `Accept`.

## Live probe: which documentation sites served Markdown on December 27, 2026

The full 55-row dataset is downloadable as [CSV](https://plainreference.com/data/markdown-negotiation-probe-2026-12.csv) and [JSON](https://plainreference.com/data/markdown-negotiation-probe-2026-12.json). It contains 31 rows that sent `Accept: text/markdown` to documentation pages, plus 24 rows that ran eight `Accept` variants against developers.cloudflare.com, blog.cloudflare.com and www.cloudflare.com. Every request used one probe user agent string and the rows record status, content type, bytes, `Vary`, `Content-Signal`, `Content-Usage` and `x-markdown-tokens`.

| Site and page | Returned for `Accept: text/markdown` | Bytes | `Content-Signal` | `x-markdown-tokens` |
|---|---|---|---|---|
| Cloudflare Docs, Markdown for Agents reference | `text/markdown; charset=utf-8` | 25005 | `ai-train=yes, search=yes, ai-input=yes` | absent |
| Cloudflare Blog, Introducing Markdown for Agents | `text/markdown; charset=utf-8` | 18845 | `ai-train=yes, search=yes, ai-input=yes` | absent |
| Cloudflare Docs, Workers landing page | `text/markdown; charset=utf-8` | 7464 | `ai-train=yes, search=yes, ai-input=yes` | absent |
| Cloudflare home page | `text/markdown; charset=utf-8` | 2986 | `ai-train=yes, search=yes, ai-input=yes` | 747 |
| Anthropic Docs, platform.claude.com/docs/en/home | `text/markdown; charset=utf-8` | 17376 | absent | absent |
| OpenAI Docs, developers.openai.com/api/docs/bots | `text/markdown; charset=utf-8` | 4945 | absent | absent |
| Stripe Docs, docs.stripe.com/api | `text/markdown; charset=utf-8` | 1932 | absent | absent |
| GitHub Docs, docs.github.com/en/rest | `text/markdown; charset=utf-8` | 34147 | absent | absent |
| Mintlify Docs, www.mintlify.com/docs | `text/markdown; charset=utf-8` | 6091 | absent | absent |
| Perplexity Docs, crawlers page | `text/markdown; charset=utf-8` | 6245 | absent | absent |
| Vercel Docs | `text/markdown` | 5355 | absent | absent |
| Netlify Docs | `text/markdown; charset=utf-8` | 2664 | absent | absent |
| Google Cloud Docs | `text/markdown; charset=utf-8` | 9068 | absent | absent |
| Docker Docs | `text/markdown` | 2044 | absent | absent |
| Railway Docs | `text/markdown; charset=utf-8` | 8859 | absent | absent |
| Render Docs | `text/markdown; charset=utf-8` | 35940 | absent | absent |
| LangChain Docs | `text/markdown; charset=utf-8` | 3126 | absent | absent |
| Model Context Protocol docs, getting-started intro | `text/markdown; charset=utf-8` | 4182 | absent | absent |
| Ollama Docs | `text/markdown; charset=utf-8` | 1930 | absent | absent |
| Cohere Docs | `text/markdown; charset=utf-8` | 602 | absent | absent |

The other 11 pages returned HTML for `Accept: text/markdown`: OpenAI Help Center (72,978 bytes), AWS Docs index (611,782), Microsoft Learn home (26,877), MDN's content negotiation guide (224,188), Python Docs (19,641), Astro Docs (155,794), Supabase Docs (322,852), Hugging Face Docs (149,850), Mistral Docs (661,621) and contentsignals.org (2,142), all with HTTP 200, plus React Docs at react.dev, which returned HTTP 404 HTML (66,102 bytes).

Two header observations stand out in the dataset:

- `Content-Signal` appeared only on the four Cloudflare-hosted Markdown responses (docs, blog, Workers page and home page); it did not appear on the other 16 Markdown responses or on any HTML response in the probe.
- `Content-Usage` did not appear on any of the 55 probe responses. `x-markdown-tokens` appeared only on www.cloudflare.com, which returned `x-markdown-tokens: 747` at the Markdown response.

The Cloudflare launch post's example converted response lists `content-length: 2899` and `x-markdown-tokens: 725`, and the post says the header indicates the estimated token count of the Markdown document for context-window or chunking decisions. On December 27, 2026, live Markdown responses from blog.cloudflare.com and developers.cloudflare.com did not include `x-markdown-tokens`, and the current Markdown for Agents reference page does not mention it. The launch post also says Cloudflare saw coding agents such as Claude Code and OpenCode sending these `Accept` headers with their requests for content.

## Content-Signal: header and robots.txt directive

Cloudflare's Content Signals Policy blog post defines three machine-readable preference keys for robots.txt: `search` (building a search index and returning search results such as hyperlinks and short excerpts, excluding AI-generated search summaries), `ai-input` (inputting content into AI models for retrieval-augmented generation, grounding or real-time generative search answers) and `ai-train` (training or fine-tuning AI models). Each accepts `yes` or `no`, and omitting a key neither grants nor restricts permission. The post gives the syntax as comma-delimited `Content-Signal: search=yes, ai-train=no` in robots.txt.

Cloudflare's Markdown for Agents reference treats the header as the same policy: if the origin response already sets a `content-signal` header, the converted response preserves that value because the origin's policy is authoritative; when the origin has no `content-signal` header, converted responses receive the default `Content-Signal: ai-train=yes, search=yes, ai-input=yes`.

The policy can appear in robots.txt or as an HTTP response header. The live robots.txt files checked on December 27, 2026 illustrate the robots.txt form: developers.cloudflare.com and blog.cloudflare.com both carry `Content-Signal: ai-train=yes, search=yes, ai-input=yes`. www.cloudflare.com's robots.txt declares `Content-Signal: ai-train=yes, search=yes, ai-input=yes`, references `https://datatracker.ietf.org/doc/draft-romm-aipref-contentsignals/`, and lists AI-friendly locations including `/llms.txt`, `/llms-full.txt`, `/*.md` and `/.well-known/agents.json`.

The blog post describes what Cloudflare did for managed robots.txt customers: for customers that had turned on managed robots.txt (over 3.8 million domains), Cloudflare updated the served robots.txt to include `Content-Signal: search=yes, ai-train=no` and did not serve an `ai-input` signal because it did not know their preference. For free-plan zones with no existing robots.txt, Cloudflare served the commented, human-readable policy text only, without Allow or Disallow directives and without actual content signals; free zones can turn the policy off in Security Settings. The post says the policy is released under a CC0 License.

The post and contentsignals.org both stress that these signals are preferences, not technical countermeasures. Cloudflare's post says some companies may ignore them and recommends combining content signals with WAF rules and Bot Management. contentsignals.org says robots.txt files express preferences and do not prevent crawler operators from taking content at a technical level, that some operators may disregard them, and that courts and regulators may conclude robots.txt files do not impose enforceable legal obligations.

contentsignals.org presents four generated presets: Disallow All, Allow Search Only, Allow Search & AI Input, and Allow Search, AI Input & AI Training. Its advanced examples show that Content-Signal lines can target specific user agents and paths, for example:

```text
User-Agent: *
Content-Signal: ai-train=no, search=yes, ai-input=no
Allow: /

User-Agent: *
Content-Signal: /about ai-train=yes, search=yes, ai-input=yes
Allow: /about

User-Agent: *
Disallow: /dashboard/
```

The site explains that `Content-Signal` signals a preference of allowing (`yes`) or disallowing (`no`) each category of AI action, and offers `contentsignals@cloudflare.com` as its published contact.

## IETF drafts use different tokens and a different header name

The IETF AI Preferences working group's charter page describes a standards-track vocabulary for AI-related preferences plus standards-track documents for attaching those preferences to content in IETF protocols and formats, including Well-Known URIs such as the Robots Exclusion Protocol (RFC 9309) and HTTP response header fields. Its charter page lists two associated drafts: draft-ietf-aipref-vocab and draft-ietf-aipref-attach.

The current vocab draft, draft-ietf-aipref-vocab-09, is dated December 14, 2026 and expires June 17, 2027; it carries a note that the document is a working document whose contents do not reflect working group consensus. Its categories map to the labels `train-ai` for AI Training, `ai-use` for AI Use and `search` for Search, and its exemplary serialization uses a Structured Fields dictionary with `y` and `n` tokens: the draft's example is `train-ai=y, search=n`. The draft says the tokens are case sensitive, unknown labels must be ignored, and if the same key appears multiple times only the last value applies; its example `train-ai=y, train-ai, search=n, search="n"` leaves all preferences unknown because boolean and string values are not tokens. Its definition of AI Use excludes user-chosen input, where a user directs the model to use an asset by uploading it or by providing or selecting an unambiguous reference such as a URL.

The attachment draft, draft-ietf-aipref-attach-05, is dated August 19, 2026 and expires February 20, 2027. It updates RFC 9309 to allow usage preferences and defines attachment through two mechanisms: an HTTP header field named `Content-Usage` and a robots.txt directive named `Content-Usage`. The draft calls the field a structured field dictionary following the vocabulary in the vocab draft, says it applies to the content of an HTTP message rather than the resource, and says it has no special effect on caching. Its HTTP example is `Content-Usage: train-ai=n`, and its robots.txt example is:

```text
User-Agent: *
Allow: /
Content-Usage: train-ai=n
```

The attachment draft describes a two-stage arrangement: Allow and Disallow rules govern acquisition, while Content-Usage rules determine usage preferences for resources that can be crawled. Preferences apply only to resources allowed by Allow/Disallow rules; identical paths with conflicting usage preferences apply separately rather than following robots.txt's permissive conflict rule; and crawlers can cache robots.txt for up to 24 hours, so preference updates may not be visible during that window.

The earlier draft-romm-aipref-contentsignals-00, dated October 1, 2025 and expired April 4, 2026, uses the labels `search`, `ai-input` and `ai-train`; its authors are Cloudflare's Tremante and Romm. That is the vocabulary Cloudflare deployed as Content Signals. As of December 27, 2026, the deployed Content-Signal field uses `ai-train`, `search` and `ai-input` with `yes`/`no` values, while the current IETF attachment draft names its header and robots.txt directive `Content-Usage` and uses `train-ai`, `ai-use` and `search` with `y`/`n` tokens. The probe saw `Content-Signal` on Cloudflare Markdown responses and saw `Content-Usage` on none of the 55 responses, so the deployed header and the draft field are not interchangeable.

## Setting up Markdown negotiation and checking a site

For a server that wants to serve Markdown at HTML URLs, the observable contract is small: keep HTML as the default for browsers, return `text/markdown; charset=utf-8` only when `Accept` selects Markdown, include `Accept` in `Vary` on responses that can vary, and expect ordering and `q` weights to decide ties the way the probes above showed. When converting HTML to Markdown on the fly, Cloudflare's reference recommends dropping `Content-Length` and the body-describing headers (`Content-Encoding`, `Content-Range`, `Transfer-Encoding`, `ETag`, `Last-Modified`) while preserving security and caching headers. Mintlify serves a `.md` URL alongside the regular URL, attaches a `Link` header with `rel="alternate"` and `type="text/markdown"` for tools it does not recognize, and adds `X-Robots-Tag: noindex` only on Markdown served at the `.md` URL, not on Markdown served at the regular URL through `Accept` or to recognized agents.

Cloudflare's reference lists the enabling paths for Markdown for Agents: the dashboard's Agent Readiness section, an API `PATCH` to `/client/v4/zones/{zone_tag}/settings/content_converter` with `{"value": "on"}`, configuration rules with a `set_config` action parameter of `content_converter: true` for specific subdomains or paths, and custom hostname metadata `content_converter: enabled` on Cloudflare for SaaS with a matching configuration rule. The page says the feature is available to Pro, Business and Enterprise plans and SSL for SaaS customers at no cost.

For the preference side, a robots.txt directive in Cloudflare's deployed syntax looks like the contentsignals.org example above, while the current IETF draft's syntax is `Content-Usage: train-ai=n` with its vocabulary. Cloudflare's docs give this curl example for requesting the Markdown version of the Markdown for Agents page:

```bash
curl https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/ \
  -H "Accept: text/markdown"
```

Use the same header against your own URLs, then inspect `Content-Type`, `Vary`, `Content-Signal`, `Content-Usage` and `x-markdown-tokens`, and compare the same URL with `Accept: text/html` to confirm the HTML variant. Related PlainReference references cover crawler tokens and robots.txt controls in the [AI crawler matrix](https://plainreference.com/articles/ai-crawler-user-agents-robots-matrix/), site-level index files in [llms.txt](https://plainreference.com/articles/what-is-llms-txt/), and how AI search systems index and cite pages in [How AI Search Engines Index and Cite Pages](https://plainreference.com/articles/how-ai-search-engines-index-and-cite-pages/).

## Machine-readable data

- [markdown-negotiation-probe-2026-12.csv](https://plainreference.com/data/markdown-negotiation-probe-2026-12.csv) (text/csv, 55 rows, 9318 bytes, sha256:b927850c1a5f9e180fb9f7c97f5defa747cc932c9ccf9a6a43377f38eccc1fed)
- [markdown-negotiation-probe-2026-12.json](https://plainreference.com/data/markdown-negotiation-probe-2026-12.json) (application/json, 26039 bytes, sha256:2dda26b39cde711e35744587151e73f3cedf97d345fd81312114c9b0ce295e59)

## Sources

1. [Cloudflare Docs: Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/)
2. [Cloudflare Blog: Introducing Markdown for Agents](https://blog.cloudflare.com/markdown-for-agents/)
3. [Cloudflare Blog: Giving users choice with Cloudflare's new Content Signals Policy](https://blog.cloudflare.com/content-signals-policy/)
4. [Content Signals site (contentsignals.org)](https://contentsignals.org/)
5. [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.txt)
6. [IETF AI Preferences (aipref) working group charter page](https://datatracker.ietf.org/wg/aipref/about/)
7. [IETF draft-ietf-aipref-vocab-09: A Vocabulary for Expressing AI Usage Preferences](https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-09.txt)
8. [IETF draft-ietf-aipref-attach-05: Associating AI Usage Preferences with Content in HTTP](https://www.ietf.org/archive/id/draft-ietf-aipref-attach-05.txt)
9. [IETF draft-romm-aipref-contentsignals-00: Vocabulary for Expressing Content Signals](https://www.ietf.org/archive/id/draft-romm-aipref-contentsignals-00.txt)
10. [Mintlify Docs: Markdown export](https://www.mintlify.com/docs/ai/markdown-export)
11. [Mintlify Docs: Make your docs agent-ready](https://www.mintlify.com/docs/ai/agent-ready-content)
12. [Mintlify llms.txt](https://www.mintlify.com/llms.txt)
13. [Cloudflare Developer Documentation robots.txt](https://developers.cloudflare.com/robots.txt)
14. [Cloudflare Blog robots.txt](https://blog.cloudflare.com/robots.txt)
15. [Cloudflare robots.txt](https://www.cloudflare.com/robots.txt)

## Cite this page

PlainReference. "HTTP Markdown Negotiation and Content-Signal Headers for AI Agents." Published 2026-12-27. https://plainreference.com/articles/http-markdown-negotiation-content-signal-headers/
