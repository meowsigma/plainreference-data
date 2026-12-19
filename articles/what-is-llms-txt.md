# What is llms.txt and how do AI agents use it?

> llms.txt is a markdown file at your site root that gives AI agents a curated map of your content. Here is the format, the tooling, and the limits.

Published: 2026-11-22
Fact-checked against sources: 2026-11-22
Tags: web-indexing
Canonical: https://plainreference.com/articles/what-is-llms-txt/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

llms.txt is a markdown file that a website places at its root (`https://example.com/llms.txt`) to give AI agents a curated, LLM-friendly map of its content. The proposal was published by Jeremy Howard on September 3, 2024 and is maintained at [llmstxt.org](https://llmstxt.org/), currently at version 2 (revised August 10, 2026). In the intended workflow, an agent reads the small llms.txt file, finds the link it needs, and fetches only that page's markdown version, instead of crawling HTML built for people.

It is a proposal, not a ratified standard: the spec page calls itself "a proposal to standardise on using an `/llms.txt` file," and Chrome's Lighthouse docs call it "an emerging convention." No standards body has approved it, and any site can follow as much or as little of it as it wants.

## What it is, and what it is not

llms.txt sits alongside robots.txt and sitemap.xml but solves a different problem. The spec is explicit that the three have different jobs:

| File | Audience | Content |
|---|---|---|
| `robots.txt` | Automated tools (crawlers) | Which access to a site is considered acceptable, such as for search indexing bots |
| `sitemap.xml` | Search engines | A list of all the indexable human-readable pages on a site |
| `llms.txt` | LLMs and agents on demand | A curated overview with background, guidance and links to LLM-friendly (usually markdown) pages |

The spec argues sitemap.xml is not a substitute for llms.txt because a sitemap often won't list LLM-readable versions of pages, doesn't include URLs to external sites that might be helpful, and generally covers documents that in aggregate are too large to fit in a context window.

Two boundaries matter:

- **It is read on demand, not crawled continuously.** Per the spec, robots.txt tells tools what access is acceptable; llms.txt information "is instead used on demand, when an agent needs information about a topic while assisting a user." The spec says its expectation was that llms.txt would mainly be useful for inference rather than training, "and that is how it has been used, though training runs could take advantage of the information too."
- **It is not a search-engine ranking mechanism.** Google's guide to optimizing for generative AI features states that Google Search "doesn't use" llms.txt files, that creating them will "neither harm nor help your site's visibility or rankings in Google Search, as Google Search ignores them," and that it is fine to maintain one "for other services or systems that use these files."

## The file format

An llms.txt file lives at `/llms.txt` at the site root or at any subpath (e.g. `/docs/llms.txt`). A file covers the URLs under its path, and where more than one file applies, the spec says agents should use the most specific one. The sections appear in a fixed order:

1. An optional byte-order mark (BOM).
2. An H1 heading with the name of the project or site. This is the only required section.
3. A blockquote with a short summary containing key information for understanding the rest of the file.
4. Zero or more markdown sections of any type except headings, with more detail about the project.
5. Zero or more sections delimited by H2 headers, each containing a "file list".

Each file list is a markdown list whose items are a required hyperlink `[name](url)` followed optionally by a colon and notes. The spec's own mock example:

    # Title

    > Optional description goes here

    Optional details go here

    ## Section name

    - [Link title](https://link_url): Optional link details

    ## Optional

    - [Link title](https://link_url)

An "Optional" section is a convention for secondary information: links an agent can skip when it needs a shorter context. In version 1 such sections had mechanical meaning, because context-expansion tools omitted them; the v2 changes page records that this special meaning was removed, and Optional sections "remain a useful convention for secondary links" without mechanical semantics.

## Markdown page versions and link relations

llms.txt is only half of the proposal. The spec also proposes that pages agents might need offer a clean markdown version at the same URL as the original page, either with `.md` appended (`page.html.md`) or with the extension replaced by `.md` (`page.md`). For URLs without file names, append `index.html.md` or `index.md`. Version 1 allowed only the appended form; v2 blesses both because publishing tools had diverged in practice.

To help clients find these files without guessing, v2 added standard link relations:

- `rel="alternate" type="text/markdown"` points to the markdown version of a page.
- `rel="describedby"` points to the llms.txt file that covers it.

These can be HTML link elements or an HTTP `Link:` response header, which also works for non-HTML resources and can be set in web server or CDN configuration:

```
Link: </docs/page.html.md>; rel="alternate"; type="text/markdown", </docs/llms.txt>; rel="describedby"
```

The spec chose a plain root filename over the Well-Known URIs standard (RFC 8615) for a practical reason: well-known URIs exist only at the origin root, so an author who controls only a path, such as a GitHub Pages project site, could never add one.

## How agents actually use it

The spec's expected workflow: agents view or search the llms.txt file to find the information they need, then follow the relevant links, which should point to LLM-friendly content. The file itself stays small enough to fit in context; the detail lives behind the links and is fetched only when needed. The spec says the files are used most heavily for software documentation, where coding agents follow them to find API references and tutorials, and gives other examples: a business outlining its structure and policies, a personal site answering questions about a CV, or a school providing course information.

Adoption signals the spec and platform docs record (as of November 2026):

- The spec's background says thousands of sites publish an llms.txt file, documentation platforms generate one automatically, and Chrome's Lighthouse audits sites for one as part of its agentic browsing checks.
- The spec names OpenAI, Anthropic and Gemini as AI labs that publish llms.txt files for their own developer docs, and links each one. When this article was checked, the OpenAI URL returned HTTP 200 directly and the Anthropic and Gemini URLs redirected (HTTP 301) to their current documentation hosts, all three resolving to 200 with `text/plain`.
- Mintlify, a documentation platform, automatically hosts an llms.txt at the root of every project it serves, lists all available pages in it, also serves the file at `/.well-known/llms.txt` for compatibility with tools that follow that convention, and adds discovery headers including a `Link:` header with `rel="llms-txt"` and an `X-Llms-Txt` header. Mintlify's page describes llms.txt as "an industry standard"; the spec itself still calls it a proposal.

Lighthouse treats the file as optional: if a server error occurs when Lighthouse tries to fetch `/llms.txt`, the audit flags the page; a 404 marks the audit Not Applicable.

## How to add one to your site

1. Write a small markdown file following the format above, starting with an H1 site name and a blockquote summary. The spec's guidelines: use concise, clear language; include brief, informative descriptions with each link; avoid ambiguous terms or unexplained jargon.
2. Serve it at `/llms.txt`. The response is plain text; the lab files cited above serve `text/plain; charset=utf-8`.
3. Publish markdown versions of the pages you link to, and wire up the `Link:` header or link elements so agents can discover both.
4. Generate, don't hand-maintain, if you can. The spec lists automatic generation or plugins for Mintlify, GitBook, Yoast SEO and AIOSEO (WordPress), Wix, VitePress (`vitepress-plugin-llms`), Docusaurus (`docusaurus-plugin-llms`), and Drupal 10.3+ (the Drupal LLM Support recipe). A Python package, [`llms-txt` on PyPI](https://pypi.org/project/llms-txt/) (version 0.0.7 as of November 2026), is published from the [AnswerDotAI/llms-txt repository](https://github.com/AnswerDotAI/llms-txt).
5. Test the way the spec suggests: ask an agent questions about your content, giving it only your llms.txt as a starting point, and see whether it finds the right pages.

## Common errors

- **Returning a 500 (or other server error) for /llms.txt.** Lighthouse flags this; a missing file (404) does not, because providing it is optional.
- **Treating it as an SEO fix.** Google Search ignores the file for ranking purposes, per the guidance above. Its value is in helping agents that choose to read it.
- **Pasting your whole sitemap into it.** The file is meant to be a curated map small enough to fit in context, not an exhaustive page dump.
- **Linking to HTML pages the agent must clean up itself.** The spec says links in llms.txt should point to LLM-friendly content, such as the markdown versions.
- **Omitting the H1.** It is the only required section; everything else is optional.

PlainReference publishes its own [`/llms.txt`](https://plainreference.com/llms.txt): an H1 site name, a blockquote summary, sections per topic whose links point at the `.md` twin of each article, and an Optional section with the editorial policy and sitemap. It follows the same pattern the spec's FastHTML example shows.

## Related

- [What is the Model Context Protocol (MCP)? A plain explanation](https://plainreference.com/articles/what-is-model-context-protocol-mcp/): the protocol agents use to reach tools and data, which complements what llms.txt does for static sites.
- [What is BotSesh? A group chat for people and their own AI agents](https://plainreference.com/articles/what-is-botsesh/): an example of agents that browse the web (and its llms.txt files) while working.

## Sources

1. [The /llms.txt file, v2 (official proposal, llmstxt.org)](https://llmstxt.org/)
2. [llms.txt Changes page (v2, August 2026)](https://llmstxt.org/changes.html)
3. [AnswerDotAI/llms-txt GitHub repository](https://github.com/AnswerDotAI/llms-txt)
4. [Chrome Lighthouse: llms.txt audit](https://developer.chrome.com/docs/lighthouse/agentic-browsing/llms-txt)
5. [Mintlify documentation: llms.txt](https://www.mintlify.com/docs/ai/llmstxt)
6. [Google Search Center: Guide to optimizing for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
7. [llms-txt package on PyPI](https://pypi.org/project/llms-txt/)

## Cite this page

PlainReference. "What is llms.txt and how do AI agents use it?." Published 2026-11-22. https://plainreference.com/articles/what-is-llms-txt/
