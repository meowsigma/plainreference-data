# Plausible Analytics docs audit: stub proxy guides, CF header gap

> An audit of 154 Plausible docs pages found four removed proxy guide stubs, a Cloudflare header gap, a dead integration link, a typo and screen-size wording drift.

Published: 2026-12-31
Fact-checked against sources: 2026-12-31
Tags: dev-tools, web-indexing
Canonical: https://plainreference.com/articles/plausible-docs-audit/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

Plausible Analytics publishes 154 documentation URLs in its docs sitemap. On December 31, 2026, 153 returned HTTP 200 directly, while the docs root at `https://plausible.io/docs/` answered 302 to `https://plausible.io/docs`, which returned 200. Sixteen pages carry an observable issue: four proxy guide pages are removal stubs, the Cloudflare guide omits a header step that Plausible's own API reference requires, the dashboard label "Screen Size" describes device categories rather than pixel dimensions, one integration link points at a host that does not resolve, one troubleshooting sentence has a missing space, and docs navigation links use a redirecting root URL.

This teardown records what the pages show, backed by live status checks plus a downloadable per-page dataset. It makes no claims about traffic, customers, or anything the docs do not publish.

## Scope, method and the downloadable audit table

The set covers the 154 URLs listed in the Plausible docs sitemap, fetched on December 31, 2026. All pages resolved to HTTP 200 after redirects; the docs root itself is the one raw 302. Body text, H1 titles and internal links were extracted from the fetched HTML. Internal links were checked as well: 162 were found, 161 returned 200, and the remaining `/docs/` link returned 302 to `/docs`.

The audit table is available as [CSV](https://plainreference.com/data/plausible-docs-audit-2026-12.csv) and [JSON](https://plainreference.com/data/plausible-docs-audit-2026-12.json). Each row records the page slug, URL, H1 title, HTTP status, body word count, and a flags field naming the defect observed on that page. Sixteen rows carry a flag: `docs`, `devices`, `metrics-definitions`, `screen-resolution`, `file-downloads-tracking`, `form-submissions-tracking`, `outbound-link-click-tracking`, `events-api`, `proxy/introduction`, `proxy/guides/cloudflare`, `proxy/guides/akamai`, `proxy/guides/cloudfront`, `proxy/guides/deno`, `proxy/guides/fastly`, `integration-guides` and `troubleshoot-integration`.

Plausible's `/llms.txt` returned 200 and lists 27 URLs; 25 returned 200. The placeholder path `https://plausible.io/js/pa-XXXXX.js` returned 404, and `https://plausible.io/mcp` answered 405 to a plain GET. The placeholder pattern appears in Plausible's llms.txt snippet guidance and the Cloudflare proxy guide example, while the MCP endpoint is live and OAuth-gated as described below. For teams that want agents to read documentation in markdown rather than HTML, the format is covered in [What is llms.txt and how do AI agents use it?](https://plainreference.com/articles/what-is-llms-txt/).

## Four proxy guide pages are removal stubs

The guides at `/docs/proxy/guides/akamai`, `/docs/proxy/guides/cloudfront`, `/docs/proxy/guides/deno` and `/docs/proxy/guides/fastly` each returned HTTP 200. Their main content is 28 or 29 words, and each says:

> We've removed old proxying instructions due to them being out of date. See our general proxying guide.

They remain in the docs sitemap, yet no other docs page links to them; each has one descriptive link, to `/docs/proxy/introduction`. A reader following the sitemap lands on four near-empty pages that carry no setup steps. A maintainer can either redirect these four URLs to `/docs/proxy/introduction` or remove them from the sitemap and navigation.

## Cloudflare guidance omits the CF-Connecting-IP step

On `/docs/events-api`, the request headers section says:

> If the request also carries a CF-Connecting-IP header, Plausible uses that address instead of X-Forwarded-For. When your proxy runs on Cloudflare (a Worker, for example), Cloudflare can fill this header with the proxy's own outgoing address, so set CF-Connecting-IP to the visitor's IP address as well.

The `/docs/proxy/introduction` page repeats the explicit requirement:

> If your proxy runs on Cloudflare, also set the CF-Connecting-IP header to the visitor's IP address, as Plausible reads it before X-Forwarded-For.

It also says "Most CDN-level proxies such as Cloudflare Workers or Vercel rewrites handle this automatically." That sentence sits a few lines above the Cloudflare-specific instruction to set the header explicitly, and the Events API wording explains why an explicit set is needed: Cloudflare can fill the header with the proxy's own outgoing address.

The Cloudflare guide's worker code does not set the header explicitly. Its `postData` function copies `event.request` into a new `Request`, deletes the `cookie` header and fetches `https://plausible.io/api/event` with that request:

```js
async function postData(event) {
  const request = new Request(event.request);
  request.headers.delete('cookie');
  return await fetch("https://plausible.io/api/event", request);
}
```

Neither `CF-Connecting-IP` nor `X-Forwarded-For` appears anywhere in the guide. A Worker following the guide relies on headers already present on the incoming request; Cloudflare's own behavior described on the Events API page shows that this header may carry the Worker's outgoing address, which is the case the guide does not handle. The concrete fix is to add an explicit `CF-Connecting-IP` assignment to the Worker code and align the introduction's automatic-handling sentence with the Events API wording.

## "Screen Size" labels device categories, not pixel dimensions

Six pages use screen-size wording that conflicts with Plausible's own explanation of what the metric records. On `/docs/devices`, the opening sentence says:

> The Browsers, Operating Systems and Devices tabs show the screen size, browser and operating system (OS) of your visitors.

The same page's Devices section says:

> Devices are categorized into desktop, mobile or tablet. This is derived from the User-Agent HTTP header. The full User-Agent is discarded. To see exact resolutions such as 1920x1080, you can track screen resolution with a custom property.

On `/docs/metrics-definitions`, the metric named "Screen Size" is defined as "Shows the devices used by your visitors. Devices are categorized into desktop, mobile or tablet." On `/docs/screen-resolution`, Plausible states plainly:

> Plausible doesn't record screen resolutions by default.

It also says "The Devices report groups your visitors into desktop, mobile and tablet." Three event pages repeat the loose label in lists such as "Devices (screen size, browser, OS) that click on file download" on `/docs/file-downloads-tracking`, "Devices (screen size, browser, OS) that submit forms" on `/docs/form-submissions-tracking`, and "Devices (screen size, browser, OS) that click on external links" on `/docs/outbound-link-click-tracking`.

The underlying behavior is consistent: device class comes from the User-Agent header, and exact resolutions require a Business-plan custom property. The wording is what drifts. Renaming the dashboard metric and the event-page lists to device type or device category would stop readers from expecting pixel dimensions in the Devices report.

## Dead integration link, typo and redirecting docs breadcrumb

`/docs/integration-guides` lists community integrations in tables, including this TypeDoc row:

> TypeDoc: TypeDoc Plausible plugin for your built HTML docs

The TypeDoc link points to `https://typedoc-plausible.ale.sh/`. On December 31, 2026, the host did not resolve: DNS returned NXDOMAIN for `typedoc-plausible.ale.sh`. The row should be updated to a live destination or removed.

`/docs/troubleshoot-integration` contains this sentence:

> Our testing tool launches automatically in the backgroundto send test traffic to your site.

The missing space turns "background to" into "backgroundto".

Docs navigation links to `/docs/` rather than `/docs`. The markup contains 470 `href="/docs/"` links across the 154 pages, including navbar, sidebar and breadcrumb links (markup classes navbar__item, menu__link, breadcrumbs__link). A raw request to `https://plausible.io/docs/` answers 302 with `https://plausible.io/docs` as the redirect target, which returns 200. Switching those links to `/docs` removes a redirect hop from every docs page.

## What checks out: the MCP endpoint is live and OAuth-gated

`/docs/mcp` advertises the server URL `https://plausible.io/mcp` and states that no Plausible API key is needed. A live probe confirms the endpoint responds rather than being absent: a plain GET to `/mcp` returned 405, and a JSON-RPC `initialize` POST returned 401 with the header `WWW-Authenticate: Bearer resource_metadata="https://plausible.io/.well-known/oauth-protected-resource/mcp"`. The metadata URL returned 200 with the body:

```json
{"resource":"https://plausible.io/mcp","scopes_supported":["sites:read:*","stats:read:*"],"authorization_servers":["https://plausible.io"],"bearer_methods_supported":["header"]}
```

That matches the OAuth connection flow described on `/docs/mcp`. For the authorization mechanics behind this pattern, see [MCP server authentication: OAuth, CIMD and DCR](https://plainreference.com/articles/mcp-server-authentication-oauth-cimd-dcr/).

## Who maintains the docs

The About page says "Uku Taht started Plausible in December 2018" and that Marko Saric joined in 2020 "to handle marketing and communications." The docs team page lists Uku Taht under Design and development and Marko Saric under Marketing and communication, alongside a core team of 11 people. The Contact page returned 200 and exposes `hello@plausible.io` plus the company LinkedIn page at `https://www.linkedin.com/company/plausible-analytics/`.

PlainReference offers a $500 audit plus a three-document fix pilot for documentation sets like this one, or a $2,000/month retainer at up to 12 hours per week. The concrete fixes visible in this audit are: redirect or retire the four proxy stub pages; add an explicit `CF-Connecting-IP` assignment to the Cloudflare Worker guide and reconcile the introduction's wording with the Events API; rename "Screen Size" wording to device category across six pages; replace the unresolvable TypeDoc link; fix "backgroundto" on the troubleshooting page; and point docs navigation at `/docs` instead of `/docs/`.

The [audit dataset](https://plainreference.com/data/plausible-docs-audit-2026-12.json) records the exact pages behind each finding so a maintainer can verify them against production URLs.

## Machine-readable data

- [plausible-docs-audit-2026-12.csv](https://plainreference.com/data/plausible-docs-audit-2026-12.csv) (text/csv, 154 rows, 16148 bytes, sha256:725799fc409de7ed43ac53727fb4f0a321e856a106cd9b2e3672bd1ae07e8f7d)
- [plausible-docs-audit-2026-12.json](https://plainreference.com/data/plausible-docs-audit-2026-12.json) (application/json, 33025 bytes, sha256:42291815f7f9694c20d690773ca8427e2ec137c012f72e373df649d209077f7b)

## Sources

1. [Plausible Analytics documentation root](https://plausible.io/docs/)
2. [Plausible docs: Top devices, browsers and operating systems](https://plausible.io/docs/devices)
3. [Plausible docs: Metrics definitions](https://plausible.io/docs/metrics-definitions)
4. [Plausible docs: Track your visitors' screen resolution](https://plausible.io/docs/screen-resolution)
5. [Plausible docs: File downloads tracking](https://plausible.io/docs/file-downloads-tracking)
6. [Plausible docs: Form submissions tracking](https://plausible.io/docs/form-submissions-tracking)
7. [Plausible docs: Outbound link tracking](https://plausible.io/docs/outbound-link-click-tracking)
8. [Plausible docs: Bypass adblockers with a proxy](https://plausible.io/docs/proxy/introduction)
9. [Plausible docs: Proxying Plausible through Cloudflare](https://plausible.io/docs/proxy/guides/cloudflare)
10. [Plausible docs: Proxying Plausible through Akamai](https://plausible.io/docs/proxy/guides/akamai)
11. [Plausible docs: Proxying Plausible through CloudFront](https://plausible.io/docs/proxy/guides/cloudfront)
12. [Plausible docs: Proxying Plausible through Deno Deploy](https://plausible.io/docs/proxy/guides/deno)
13. [Plausible docs: Proxying Plausible through Fastly](https://plausible.io/docs/proxy/guides/fastly)
14. [Plausible docs: Events API reference](https://plausible.io/docs/events-api)
15. [Plausible docs: Integration guides](https://plausible.io/docs/integration-guides)
16. [Plausible docs: Troubleshooting Plausible Analytics](https://plausible.io/docs/troubleshoot-integration)
17. [Plausible docs: AI integration (MCP)](https://plausible.io/docs/mcp)
18. [Plausible docs: Our team](https://plausible.io/docs/authors)
19. [Plausible MCP OAuth protected resource metadata](https://plausible.io/.well-known/oauth-protected-resource/mcp)
20. [Plausible llms.txt](https://plausible.io/llms.txt)
21. [TypeDoc plugin host linked from Integration guides](https://typedoc-plausible.ale.sh/)
22. [Plausible About](https://plausible.io/about)
23. [Plausible Contact](https://plausible.io/contact)

## Cite this page

PlainReference. "Plausible Analytics docs audit: stub proxy guides, CF header gap." Published 2026-12-31. https://plainreference.com/articles/plausible-docs-audit/
