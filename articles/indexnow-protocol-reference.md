# IndexNow Protocol Reference: Engines, Endpoints, and Rate Limits

> IndexNow as of December 2026: participating search engines, submission endpoints, key-file verification, batch limits, response codes and rate-limit rules.

Published: 2026-12-21
Fact-checked against sources: 2026-12-20
Tags: web-indexing
Canonical: https://plainreference.com/articles/indexnow-protocol-reference/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

IndexNow is a ping-and-submit protocol that tells participating search engines immediately when a URL has been added, updated, or deleted, instead of waiting for crawlers to rediscover the change on their own schedule. As of December 2026, the protocol specification is offered under a Creative Commons Attribution-ShareAlike 4.0 license, and IndexNow.org lists support from Microsoft Bing, Naver, Seznam.cz, Yandex, and Yep; the FAQ's endpoint list also includes Amazon. A submission sent to one participating endpoint is automatically shared with the other participating search engines, so the job is to notify once with correct credentials, not to fan out duplicate pings to every engine.

## Participating engines and submission endpoints

The FAQ publishes one endpoint per participating engine plus a global hub. All accept the same `url` and `key` query parameters on GET and the same JSON body on POST.

| Engine | Endpoint |
|---|---|
| Global hub | `https://api.indexnow.org/indexnow` |
| Amazon | `https://indexnow.amazonbot.amazon/indexnow` |
| Bing | `https://www.bing.com/indexnow` |
| Naver | `https://searchadvisor.naver.com/indexnow` |
| Seznam.cz | `https://search.seznam.cz/indexnow` |
| Yandex | `https://yandex.com/indexnow` |
| Yep | `https://indexnow.yep.com/indexnow` |

The Terms of Service identify Yandex N.V., Seznam.cz, a.s., and Microsoft Corporation as the sponsors of IndexNow.org and license the published protocol specification under CC BY-SA 4.0. The protocol documentation adds the sharing rule: an engine that adopts IndexNow agrees that submitted URLs are passed automatically to every other participating engine. For automation, pick one endpoint — the FAQ's examples use the global hub — and send each change there once.

## Single-URL requests

A single notification is a GET request shaped like:

```text
https://<searchengine>/indexnow?url=<url-changed>&key=<your-key>
```

The `url` value must be URL-escaped and encoded as an RFC-3986 URI; the FAQ's encoding table shows characters such as `:` becoming `%3A`, `/` becoming `%2F`, `?` becoming `%3F`, `=` becoming `%3D`, and `&` becoming `%26`. If the key file is not at the host root, add `keyLocation=` pointing at its public URL alongside `url` and `key`.

## Bulk POST requests

For a set of changed URLs, POST JSON to `/indexnow` on a participating engine. The documentation gives this shape:

```json
{
  "host": "www.example.com",
  "key": "your-indexnow-key",
  "urlList": [
    "https://www.example.com/url1",
    "https://www.example.com/folder/url2",
    "https://www.example.com/url3"
  ]
}
```

Send UTF-8 JSON with `Content-Type: application/json; charset=utf-8`. Include `keyLocation` if the key file lives outside the root directory. A POST accepts up to 10,000 URLs and may mix HTTP and HTTPS URLs; the FAQ warns that batches over 10,000 URLs may fail or return HTTP 422.

## Key format and ownership verification

An IndexNow key proves ownership of the host and authenticates submissions. The documentation sets the rules:

- Length: 8 to 128 characters. The documentation describes the permitted alphabet as lowercase `a-z`, uppercase `A-Z`, digits `0-9`, and hyphens `-`.
- Root-key option: host a UTF-8 text file named `<key>.txt` containing only the key at the root of the site, for example `https://www.example.com/<key>.txt`. This is the recommended option.
- Key-location option: host one or more UTF-8 key files elsewhere on the same host, then pass the file URL as `keyLocation` in every notification. A key file placed under a path such as `https://example.com/catalog/key123.txt` can cover URLs under `/catalog/` but not URLs under `/help/`; out-of-scope URLs may not be considered for indexing.
- Rotation: the FAQ's rotation steps are to generate a new key, replace the old `<key>.txt` file with the new `<key>.txt`, and begin submitting with the new key. Engines re-verify ownership when they see the new key during submission.

Never expose the key file in a rendered page or link it from navigation; the documentation says only the site owner and the search engines need the key and its file location.

## HTTP response codes

The documentation publishes the response table, and the FAQ adds operational detail for the common error cases.

| Code | Meaning published by IndexNow.org | What to check |
|---|---|---|
| 200 | URL submitted successfully | Standard success; the FAQ notes this means the engine received the submission, not that indexing is guaranteed |
| 202 | URL received, key validation pending | Typical on a first submission while the engine verifies the key; later successful submissions usually return 200 |
| 400 | Invalid format | Check JSON syntax, parameter names, and UTF-8 encoding |
| 403 | Key not valid | Confirm `<key>.txt` loads publicly and contains exactly the submitted key |
| 422 | URLs do not belong to the host, or the key does not match the schema | Confirm the URL domain matches the key file host and the batch stays under 10,000 URLs |
| 429 | Too many requests (potential spam) | Submission rate exceeded; see the rate-limit notes below |

The FAQ's 422 troubleshooting also lists submitting the same URL repeatedly without meaningful changes as a cause.

## Rate limits, crawl quota, and submission discipline

IndexNow.org does not publish one universal requests-per-minute number. The FAQ states that each search engine sets its own limits for IndexNow, and a 429 response means the site exceeded that engine's submission rate. On a 429, the FAQ says to check the `Retry-After` header, reduce submission frequency, avoid unnecessary or duplicate submissions, and wait at least 10 minutes before resubmitting the same URL unless it has changed significantly. In the separate guidance for frequently changing content, the FAQ recommends waiting at least 5 minutes between resubmissions of the same URL and focusing only on substantial changes. Those two durations appear in different FAQ contexts — 10 minutes is the 429 troubleshooting floor, 5 minutes is the routine debounce guidance — so an automation that responds to 429 errors should honor `Retry-After` and err toward the longer wait.

Other rules from the FAQ that shape a reliable implementation:

- Submitted URLs count against the site's crawl quota, but submitting signals importance and typically speeds crawling compared with pages left to organic crawl discovery.
- Submitting a URL does not guarantee immediate indexing; after submission an engine evaluates crawl quota, scheduling logic, and quality signals before crawling the page.
- Use IndexNow alongside XML sitemaps. IndexNow handles fresh, high-priority or frequently changing pages, while sitemaps provide the complete inventory and long-term coverage. Do not submit every URL on a site in one pass except after a migration or redesign.
- Submit redirected URLs and deleted pages too. The FAQ says 301, 302, or meta-refresh redirects and 404/410 deletions should be notified so indexes update or remove broken links.
- Do not submit URLs that changed before IndexNow was installed; use sitemaps with accurate `lastmod` values for older changes.
- For user-generated content, throttle increments rather than submitting every new item. The FAQ's example sequence is each review from 1 to 20, then every 5 up to 100, then every 10 up to 1000.
- Avoid retroactive or cosmetic layout-only updates; automate detection of real content, price, or availability changes and add debouncing so the same URL is not pinged rapidly.

## Setup options and automation checklist

The FAQ first recommends checking whether a CMS, hosting provider, or SEO plugin already supports IndexNow. Its CMS list names WordPress, Shopify, Wix, GoDaddy, Duda, XenForo, Milestone, Joomla!, Drupal, Bitrix24, PrestaShop, MODX, Shopware, OpenCart, Typo3, and Umbraco, adding that other systems may support it through plugins or extensions. Cloudflare offers native IndexNow integration according to the FAQ, though the page notes its CDN list is not exhaustive.

For a manual implementation, the FAQ's setup order is: generate the key, save it as UTF-8 `<key>.txt`, upload it to the site root or another public folder on the same host, open the key file URL to confirm it displays only the key, and then submit changed URLs. Before automating:

1. Confirm the key file is publicly reachable without login and contains exactly the key.
2. Submit one URL by GET with RFC-3986 encoding and confirm a 200; treat a first-time 202 as pending key verification, not a failure.
3. Keep bulk batches under 10,000 URLs and send `Content-Type: application/json; charset=utf-8`.
4. Log every response code and honor 429 `Retry-After` values.
5. Debounce repeated submissions for the same URL and filter cosmetic changes out.
6. Pair IndexNow with sitemap coverage instead of replacing it.

Only one endpoint needs to be called per change because submissions propagate across the participating engines; repeating the same notification to every endpoint wastes crawl quota and increases 429 risk.

## Related references

- [AI Crawler User-Agents and robots.txt Controls Matrix](https://plainreference.com/articles/ai-crawler-user-agents-robots-matrix/) — which crawler tokens identify AI agents and how robots.txt controls them alongside IndexNow pushes.
- [What is llms.txt and how do AI agents use it?](https://plainreference.com/articles/what-is-llms-txt/) — a complementary website-level convention for giving AI agents concise, curated content.

## Sources

1. [IndexNow.org home: what IndexNow is and participating engines](https://www.indexnow.org/)
2. [IndexNow.org documentation: GET/POST formats, key verification, response codes](https://www.indexnow.org/documentation)
3. [IndexNow.org FAQ: endpoints, batch limits, errors, rate limits, automation](https://www.indexnow.org/faq)
4. [IndexNow.org Terms of Service: sponsors and CC BY-SA 4.0 specification license](https://www.indexnow.org/terms)

## Cite this page

PlainReference. "IndexNow Protocol Reference: Engines, Endpoints, and Rate Limits." Published 2026-12-21. https://plainreference.com/articles/indexnow-protocol-reference/
