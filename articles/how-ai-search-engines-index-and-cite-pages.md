# How AI Search Engines Index and Cite Pages (December 2026)

> As of December 2026, ChatGPT, Bing/Copilot, Claude, Perplexity, Google AI features and Brave use separate indexes, grounding controls and citation formats.

Published: 2026-12-24
Fact-checked against sources: 2026-12-24
Tags: web-indexing, llms
Canonical: https://plainreference.com/articles/how-ai-search-engines-index-and-cite-pages/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

AI search engines do not share one index or one citation rule. As of December 2026, ChatGPT, Bing and Copilot, Claude, Perplexity, Google Search's AI Overviews and AI Mode, and Brave's Search API each document their own crawlers, grounding controls and citation formats, and they treat search indexing, model training and AI-answer grounding as separate decisions. A page can stay eligible for ordinary search results while its text is excluded from AI answers, or be opted out of an answer index and still appear as a navigational link.

## The stacks side by side

| Product | Documented indexing path | Documented citation behavior | Separate AI-answer controls |
|---|---|---|---|
| ChatGPT search | `OAI-SearchBot` surfaces sites in ChatGPT search features; `ChatGPT-User` fetches pages for user-initiated actions; ChatGPT search sometimes sends rewritten queries to search partners such as Microsoft and Shopify | Responses may include citations; View sources lists cited sources and other relevant links; ranking considers how closely a page matches the question, recency and what the user is trying to do | Opting out of `OAI-SearchBot` removes a site from ChatGPT search answers, though it can still appear as a navigational link; `GPTBot` is separate; roughly 24 hours after a robots.txt change; `ChatGPT-User` rules may not apply |
| Bing and Copilot | `Bingbot` is Microsoft's standard crawler; Copilot experiences that rely on Bing's index update when a page is removed from the Bing index | Microsoft says AI Grounding makes content eligible to inform responses, with links and citations providing a path to the original content; allowing grounding does not guarantee inclusion, traffic or payment | New AI Training and AI Grounding preferences announced October 30, 2026 and honored from February 1, 2027; AI Grounding is page-level only; both default to Allow; they do not change eligibility for regular Bing search results |
| Claude | `Claude-SearchBot` navigates the web to improve search result quality; `Claude-User` retrieves pages at user request; `ClaudeBot` is the training crawler | Web search responses include citations drawn from search results; each cited source has a URL, title, encrypted reference and up to 150 characters of cited text | Disabling `Claude-SearchBot` may reduce visibility and accuracy in user search results; disabling `Claude-User` may reduce visibility for user-directed web search; explicit `ClaudeBot` rules take priority over the general training signal |
| Perplexity | `PerplexityBot` surfaces and links sites in Perplexity search results; `Perplexity-User` fetches pages for user requests and generally ignores robots.txt | Search API returns ranked pages from Perplexity's web index with title, URL, query-relevant snippet and dates; Agent API produces a finished answer with citations | Perplexity recommends allowing `PerplexityBot`; robots.txt changes can take up to 24 hours; `PerplexityBot` is not used to train foundation models |
| Google AI Overviews and AI Mode | Responses are grounded in the Google Search index using core ranking systems and query fan-out | Google cites and links pages that support the information; supporting links appear as inline link icons, grouped source cards or expandable link carousels | Search generative AI control in Search Console manages grounding and links in Search AI features; `Google-Extended` covers training and non-Search grounding without affecting Search inclusion or ranking; snippet controls apply |
| Brave Search API | Brave's own web crawler plus opt-in signals from the Web Discovery Project; no dependency on Google or Bing | Brave lists grounding supported by citations; the LLM Context endpoint returns ranked passages for machine use | Not addressed on the public Search API page |

## How citations are produced and displayed

### ChatGPT: citations plus navigational links

OpenAI's crawler documentation separates `OAI-SearchBot`, which surfaces websites in ChatGPT search features, from `GPTBot`, which crawls content that may be used for training generative AI foundation models. Each robots.txt setting is independent, so a site can allow search indexing while disallowing training. OpenAI notes that opting out of `OAI-SearchBot` removes a site from ChatGPT search answers, but the site can still appear as a navigational link, and systems can take about 24 hours to adjust after a robots.txt change. `ChatGPT-User` is not used for automatic crawling or to decide whether content appears in Search; because its actions are initiated by a user, robots.txt rules may not apply.

OpenAI's help article says ChatGPT may search the web automatically when a question would benefit from current information, and responses that use web search may include citations. Selecting a citation opens its source, and the sources view shows cited sources and other relevant links. ChatGPT weighs page-to-question closeness, information recency and what the user is trying to do. The same article warns that search results and citations can be incomplete, outdated or incorrect, and notes that ChatGPT search sometimes partners with other search providers; OpenAI names Microsoft and Shopify privacy statements as search-provider policies. In those partnered searches, ChatGPT typically rewrites the question into one or more targeted queries.

### Bing and Copilot: grounding eligibility is not a ranking promise

Bing's crawler documentation describes `Bingbot` as its standard crawler. Its Copilot removal guide states that Copilot experiences relying on Bing's index update when Bing processes a removal signal, such as a 404 or 410 response, a `noindex` meta tag or an `X-Robots-Tag: noindex` header for non-HTML files. Permanent removal waits for a recrawl; Bing Webmaster Tools offers a temporary Block URLs tool for 90 days.

Microsoft's new AI preferences FAQ defines AI Grounding as using content as input to inform AI-generated responses, connecting an answer to web content and bringing sources and publisher expertise into the response. It says allowing grounding makes content eligible to inform responses, with links and citations providing a path to the original content, but that allowing grounding does not guarantee inclusion, traffic or payment. Indexing and ranking pages in ordinary Bing search results is not grounding, and the training and grounding preferences do not change eligibility for traditional Bing results. Microsoft also offers DisallowExtended, which permits grounding in Microsoft-operated experiences such as Bing AI Mode, AI Overviews, Copilot and Microsoft 365 but excludes grounding services Microsoft provides to third parties, naming Web IQ and Microsoft Foundry API grounding.

### Claude: every web search response carries citation fields

Anthropic's crawler article explains that `Claude-SearchBot` analyzes online content to improve the relevance and accuracy of search responses; disabling it prevents indexing for search optimization and may reduce a site's visibility and accuracy in user search results. `Claude-User` is documented for user-initiated access; disabling it prevents retrieval in response to a user query and may reduce visibility for user-directed web search.

The Claude Platform web search tool documentation says responses include citations for sources drawn from search results. Citations are always enabled for web search, and each `web_search_result_location` includes the URL, title, `encrypted_index` and `cited_text` of up to 150 characters. Those citation fields do not count toward input or output token usage, and when API outputs are displayed to end users, citations must be included and attributed to the original source. The Claude Help Center likewise says every web search response includes direct citations, source links and relevant quotes when appropriate. Three tool versions are documented: `web_search_20250305` for basic search, `web_search_20260209` adding dynamic filtering and `web_search_20260318` adding response inclusion control for agentic workflows; dynamic filtering lets Claude run code that filters results before they reach the context window.

### Perplexity: snippets are built per query, answers are cited

Perplexity's crawler documentation describes `PerplexityBot` as designed to surface and link websites in search results on Perplexity, and says it is not used to crawl content for foundation models. `Perplexity-User` supports user actions: when a user asks a question, it may visit a page to provide an accurate answer and include a link to that page; because the fetch is user-requested, it generally ignores robots.txt rules. Both settings work independently, and Perplexity says changes can take up to 24 hours.

Perplexity's Search API documentation gives a concrete view of how its index feeds machine answers. `POST https://api.perplexity.ai/search` runs a query against Perplexity's web index and returns ranked pages in `results[]`, ordered best match first. Each result carries a title and URL, a snippet of query-relevant text extracted from the page up to `max_tokens_per_page` (not the full page), and a publication date or last-updated date when known. The same page can return different text for different queries. The Search API does not call a model or write an answer; for a generated answer with citations, Perplexity directs developers to the Agent API.

### Google: grounding, corroboration and snippet eligibility

Google's attribution documentation says AI Overviews and AI Mode use Gemini models integrated with Google's core web ranking, retrieval and quality systems. For AI Overviews on web searches, the process first examines the ranked results returned to check relevance, then supplies snippets from those articles to the model. The model may run related searches through query fan-out, then synthesizes the answer using web results for grounding and cites and links the pages that support the information, a step Google calls corroboration. Supporting links can appear as inline link icons, grouped source cards or expandable link carousels showing site names, favicons and article titles; Google says the systems balance relevance and quality signals with layout and a diverse set of helpful sources.

Google is explicit about eligibility: only pages that are indexed and eligible to be shown in Search with a snippet can be shown as supporting links, and the site must also be included in Search generative AI features in Search Console. Before a response is shown, Google applies safety and policy guardrails and corroboration checks against top web results and other reliable sources. Its optimization guide adds that generative AI features in Search remain rooted in core Search ranking and quality systems, so ordinary SEO practices still apply; it also warns that creating many pages for fan-out query variations primarily to manipulate rankings or AI responses violates its scaled content abuse spam policy.

### Brave: an independent index as an agent backend

Brave's Search API page states that Brave answers every query from its own index, with no dependency on Google or Bing, and that its data comes from Brave's own web crawler plus privacy-preserving signals from users who opt in to the Web Discovery Project. The page lists grounding supported by citations among its API features and describes an LLM Context endpoint that returns ranked passages for machine use. This is a backend a developer chooses for an agent, not one of the built-in consumer assistant stacks above.

## Access, training, grounding and snippets are different decisions

Site owners often talk about blocking "AI crawlers" as one choice, but the vendor documentation separates four decisions.

**Crawl access.** Robots.txt tokens control who may fetch pages: `OAI-SearchBot`, `GPTBot`, `ChatGPT-User`, `ClaudeBot`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot` and `Perplexity-User` at the AI vendors, and `Googlebot` at Google. The token-by-token matrix, including IP verification endpoints and fallback rules, is on the companion [AI crawler user-agent and robots.txt controls matrix](https://plainreference.com/articles/ai-crawler-user-agents-robots-matrix/).

**Training.** OpenAI separates `GPTBot` from `OAI-SearchBot`. Anthropic treats explicit `ClaudeBot` robots.txt rules as more specific than the general training signal; as of October 30, 2026 it has begun recognizing the IETF aipref training preference signal across its services over time. Google documents that `Google-Extended` does not run a separate web crawler: Googlebot, GoogleOther and other training- and grounding-related crawlers record the page's `Google-Extended` status, and Google's systems apply that status to restrict downstream training and non-Search grounding. Disallowing `Google-Extended` does not affect Search inclusion or ranking, and Google's docs note that models may still output references or links to domains that disallowed it if other sites mention or link to them. Google intends to support the shared `__usage_ai-training` signal in early 2027. Microsoft's shared training preference uses `__usage_ai-training` in robots.txt and also supports a page-level AI Training choice.

**AI-answer grounding.** Google's Search generative AI control in Search Console manages whether content is used for grounding or displayed, including links, in Search generative AI features; Google says it is not used as a ranking or inclusion signal for other parts of Search. Microsoft's AI Grounding preference is page-level only and cannot be set in robots.txt; a page-level AI Training choice overrides the applicable robots.txt rule for that page. On the other stacks, the search-index crawler is also the lever: opting out of `OAI-SearchBot` removes a site from ChatGPT search answers (while navigational links may remain), and disabling `Claude-SearchBot` or `PerplexityBot` affects indexing for those products' search results.

**Snippets and previews.** Google's controls documentation says `nosnippet`, `data-nosnippet` and `max-snippet` can limit how text snippets, images or previews appear in Search results, including AI Overviews and AI Mode, and `nosnippet` and `max-snippet` can prevent content from being used as a direct input for those features. `noindex` keeps a page out of Google Search and its AI features. Bing's removal guide says `noindex` for a page removes it from the Bing index, Bing search results and Copilot experiences relying on that index, and Bingbot must be able to reach the URL so the directive can be seen. Perplexity's Search API snippet is query-relevant text extracted up to a token cap, so the passage that a query surfaces can differ from the passage another query surfaces.

`llms.txt` sits outside these crawler and grounding rules. As covered in [what llms.txt is and how agents use it](https://plainreference.com/articles/what-is-llms-txt/), it is an on-demand content map for agents, not a Google ranking mechanism; Google's guidance says Search ignores llms.txt. IndexNow notifications, described in the [IndexNow protocol reference](https://plainreference.com/articles/indexnow-protocol-reference/), tell participating engines about changed URLs, but they do not replace the per-vendor citation and grounding controls above.

## Transition dates to watch

Several documented dates fall after this article's December 2026 snapshot:

- **October 30, 2026:** Microsoft announced its new AI preferences and extended the shared AI Training preference to individual pages with a page-level AI Grounding preference. Anthropic began recognizing the IETF aipref training preference signal.
- **February 1, 2027:** Microsoft begins honoring AI Training and AI Grounding preferences as it crawls. Until then, sites using legacy `NoArchive` or `NoCache` follow Microsoft's transition plan.
- **March 1, 2027:** Microsoft's deadline to publish an AI Training preference in robots.txt or on individual pages to keep training restrictions; sites using `NoArchive` or `NoCache` that want to withhold content from grounding must publish page-level AI Grounding preferences and record a temporary grounding preference in Bing Webmaster Tools.
- **September 30, 2027:** Temporary Bing Webmaster Tools grounding preferences expire, or earlier if Microsoft recrawls the page and discovers its new grounding preference.
- **Early 2027:** Google intends to support the shared `__usage_ai-training` signal.

## A checklist for pages you want cited

1. **Keep pages crawlable and indexable for the search bot you want.** Allow `OAI-SearchBot` separately from `GPTBot`, `Claude-SearchBot` separately from `ClaudeBot`, `PerplexityBot`, `Bingbot` and `Googlebot`. Do not block the crawler that must reach the page to see snippet or noindex directives.
2. **Check snippet eligibility before blaming AI answers.** Google says supporting links require indexed pages that are eligible to show a snippet and inclusion in Search generative AI features in Search Console. If specific text must stay out of AI answers, Google's docs point to `nosnippet`, `data-nosnippet` or `max-snippet`.
3. **Treat user-initiated fetches separately.** OpenAI says `ChatGPT-User` robots.txt rules may not apply; Perplexity says `Perplexity-User` generally ignores robots.txt; Anthropic says disabling `Claude-User` prevents retrieval for user queries and may reduce user-directed web search visibility.
4. **Decide training and grounding independently.** `GPTBot` versus `OAI-SearchBot`, `ClaudeBot` versus `Claude-SearchBot`, `Google-Extended` versus the Search generative AI control, and Bing AI Training versus AI Grounding are separate levers with separate documented effects.
5. **Expect recrawl delays.** OpenAI notes about 24 hours to adjust after a robots.txt change; Perplexity says up to 24 hours; Bing and Google require a recrawl before changes take effect.
6. **Monitor the vendor dashboards.** Google points to the Generative AI performance report in Search Console and inclusion settings in Search Console; Bing Webmaster Tools provides crawl control and temporary grounding preferences; Perplexity publishes WAF rules for allowing its bots through to its IP-range endpoints.

Citation eligibility is decided per product, not per page in the abstract: a page can be indexed by one answer engine and excluded by another, and each vendor's docs define which crawler, snippet rule and grounding setting controls its links.

## Sources

1. [OpenAI API docs: Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots)
2. [OpenAI Help Center: Searching the web with ChatGPT](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt)
3. [Anthropic Privacy Center: Does Anthropic crawl data from the web, and how can site owners block the crawler?](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
4. [Claude Platform docs: Web search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)
5. [Claude Help Center: Enable and use web search](https://support.claude.com/en/articles/10684626-enable-and-use-web-search)
6. [Perplexity docs: Perplexity Crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)
7. [Perplexity docs: Search API - How Search Works](https://docs.perplexity.ai/docs/search/overview)
8. [Google Search Central: Attribution and factuality in Search generative AI features](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality)
9. [Google Search Central: Control how your content is used for generative AI at Google](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)
10. [Google Search Central: Optimizing your website for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
11. [Google Crawling docs: How the Google-Extended Product Token Works](https://developers.google.com/crawling/docs/google-extended)
12. [Bing Webmaster Tools Help: Which Crawlers Does Bing Use?](https://www.bing.com/webmasters/help/which-crawlers-does-bing-use-8c184ec0)
13. [Bing Webmaster Tools Help: FAQ - New AI Preferences](https://www.bing.com/webmasters/help/new-ai-preferences-2t1cc16d)
14. [Bing Webmaster Tools Help: How To Permanently Remove a URL or Page from Bing or Copilot](https://www.bing.com/webmasters/help/how-to-permanently-remove-a-url-or-page-from-bing-or-copilot-37c07477)
15. [Brave Search API](https://brave.com/search/api/)

## Cite this page

PlainReference. "How AI Search Engines Index and Cite Pages (December 2026)." Published 2026-12-24. https://plainreference.com/articles/how-ai-search-engines-index-and-cite-pages/
