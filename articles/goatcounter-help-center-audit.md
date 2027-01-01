# GoatCounter help center audit: wrong count.js host, CSP gap

> An audit of GoatCounter's public docs found snippet hosts that 404, curly-quote code, a split CSP guide and screen-size field drift.

Published: 2026-12-31
Fact-checked against sources: 2026-12-31
Tags: web-indexing, dev-tools
Canonical: https://plainreference.com/articles/goatcounter-help-center-audit/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

GoatCounter's public documentation spans 29 pages, and every page returned HTTP 200 when checked on December 31, 2026. Eight of those pages carry defects a reader can act on: three integration examples load `count.js` from a host that returns 404, the FAQ's Do Not Track snippet uses typographic quotes instead of JavaScript quotes, the CSP guide omits the `img-src` directive the pixel fallback needs, and the CSV export page describes screen-size fields that the latest script no longer sends.

This teardown records what the pages show, backed by live status and hash checks plus a downloadable per-page dataset. It makes no claims about traffic, customers, or anything the docs do not publish.

## Scope, method and the downloadable audit table

The set covers the 27 pages under `https://www.goatcounter.com/help/`, plus `https://www.goatcounter.com/contact` and `https://www.goatcounter.com/contribute`. All 29 returned HTTP 200 on the audit date. Two route gaps sit outside that set: `https://www.goatcounter.com/docs` returns 404, and `https://www.goatcounter.com/llms.txt` returns 404. The help root itself redirects to `/help/start`.

The audit table is available as [CSV](https://plainreference.com/data/goatcounter-help-center-audit-2026-12.csv) and [JSON](https://plainreference.com/data/goatcounter-help-center-audit-2026-12.json). Each row records the page slug, URL, H1 title, HTTP status, body word count, and a flags field naming the defect observed on that page. Eight rows carry a flag: `js`, `path`, `skip-path`, `csp`, `pixel`, `export`, `faq` and `countjs-versions`.

For teams that want agents to read documentation in markdown rather than HTML, the absence of `/llms.txt` is worth noting; the format and its limits are covered in [What is llms.txt and how do AI agents use it?](https://plainreference.com/articles/what-is-llms-txt/), and the header mechanics are covered in [HTTP markdown negotiation and Content-Signal headers](https://plainreference.com/articles/http-markdown-negotiation-content-signal-headers/).

## Three snippet pages point at a host that returns 404

The Getting started and Visitor counter pages use `//gc.zgo.at/count.js`. A live request to `https://gc.zgo.at/count.js` returned 200 on December 31, 2026. But the JavaScript API, path and skip-path pages each include an example that points elsewhere:

```
<script data-goatcounter="https://MYCODE.goatcounter.com/count"
        data-goatcounter-settings='{"path": "/hello"}'
        async src="//zgo.at/count.js"></script>
```

That snippet appears on the JavaScript API page under its path setting, and again on the path page. The skip-path page opens with:

```
<script data-goatcounter="https://MYCODE.goatcounter.com/count"
        data-goatcounter-settings='{"no_onload": true}'
        async src="//zgo.at/count.js"></script>
```

Later snippets on the same skip-path page switch back to `//gc.zgo.at/count.js`, and the path page does the same. A live request to `https://zgo.at/count.js` returned 404. So a reader who copies the first snippet on either page gets a script tag that never loads and no pageviews recorded.

The JavaScript API page also says "The script is located at http://gc.zgo.at/count.js", while its working examples use protocol-relative `//gc.zgo.at/count.js`. The `http://` wording is another inconsistency a reader can trip over when enforcing HTTPS on their site.

## CSP guidance is split across pages and misses img-src

The Content-Security-Policy page lists only two directives for the standard integration:

```
script-src  https://gc.zgo.at
connect-src https://MYCODE.goatcounter.com/count
```

It explains that `script-src` loads `count.js` and `connect-src` sends pageviews through `navigator.sendBeacon`, then points to the count.js hosting page. It does not mention `img-src`.

The Tracking pixel page says: "If you have a Content-Security-Policy then you'll have to add:" followed by

```
img-src https://MYCODE.goatcounter.com/count
```

The gap matters because the SRI versions page says the image-based fallback exists "for example due to Content-Security-Policy errors". A reader who follows only the CSP page and later depends on the pixel fallback will have no `img-src` allowance.

The Tracking pixel page carries its own contradiction. It says "The tracking pixel won’t allow recording the referrer or screen size", yet its query-parameter table lists `s - screen size, as width,height,scale`. Both statements sit on the same page.

## Screen-size fields disagree across the export docs

The CSV exports page describes a Screen size field as "x,y,scaling". The JSON exports page lists `size_stats.jsonl` as "A list of all screen width statistics for every day and path", with example rows holding only a `width` value. The Privacy policy page stores aggregate screen widths in a table whose columns are Path, Day, Width and Count. The Tracking pixel page documents the query parameter `s - screen size, as width,height,scale`.

Meanwhile, the Latest section of the SRI versions page says the current script will "Only send screen width (instead of width, height, and devicePixelRatio)". The CSV page still describes the older three-part payload while the other export pages describe width-only storage. That is a documentation mismatch, not a statement about how any particular deployment behaves.

The CSV exports page also contains a typo in a precondition sentence: it says the export "This can only be done of" “Individual pageviews” is enabled in the site settings; the intended word is evidently "if".

## The FAQ's Do Not Track snippet uses curly quotes

The FAQ says GoatCounter ignores the Do-Not-Track header and offers a way to implement it yourself by putting code "at the start of the GoatCounter script". The snippet shown is:

```
<script>
window.goatcounter = {
    no_onload: ('doNotTrack' in navigator && navigator.doNotTrack === '1'),
};
</script>
<script data-goatcounter="[..]"
    async src="//gc.zgo.at/count.js"></script>
```

The quotes are typographic curly quotes, not ASCII quotes. JavaScript string literals require ASCII quotes, and HTML attributes accept curly quotes only as ordinary characters, so the browser treats the attribute names and values incorrectly. A reader copying this snippet gets a syntax error in the script block and a malformed script tag.

The FAQ's explanation of why DNT is ignored is linked to an off-site page on the founder's personal site, `https://www.arp242.net/dnt.html`, which returned 200 on the audit date. The FAQ does not summarize the reasoning on its own page beyond listing three reasons.

## SRI hashes match the live versioned files, but the latest script has no hash

The SRI versions page publishes five stable versions with integrity values: v5 dated 9 June 2025, v4 dated 8 Dec 2023, v3 dated 1 Dec 2021, v2 dated 11 Mar 2021, and v1 dated 25 Dec 2020. It says the versioned script "will always remain the same" and that existing versions are "guaranteed to remain compatible".

On December 31, 2026, the sha384 digest computed from each live `https://gc.zgo.at/count.vN.js` file matched the integrity value listed beside that version on the page. For example, v5's listed value is:

```
sha384-atnOLvQb9t+jTSipvd75X2yginT4PjVbqDdlJAmxMm+wYElFmeR6EmLP5bYeoRVQ
```

The page recommends `gc.zgo.at/count.js` for most users and then presents the stable versions for SRI. Its Latest section lists no integrity attribute or hash of its own, so the unversioned script it recommends has no published hash to pin.

## Navigation aliases and route gaps

The help navigation markup links to `/code/csp`, `/code/path` and `/code/skip-dev`. On December 31, 2026, each of those URLs resolved to the matching `/help/` page after a redirect. The docs therefore expose alias URLs alongside their canonical paths, while `/docs` and `/llms.txt` return 404 and the help root redirects to `/help/start`.

## Who maintains the docs

The Founder's contact is verifiable independently of the help center. Martin Tournoij's personal site at `https://arp242.net/` returned 200 and states: "Working on GoatCounter and more – GitHub Sponsors. Contact at martin@arp242.net or GitHub." The GoatCounter contact page returned 200 and exposes `support@goatcounter.com`, a general support address rather than that personal founder address.

PlainReference offers a $500 audit plus a three-document fix pilot for documentation sets like this one, or a $2,000/month retainer at up to 12 hours per week. The concrete fixes visible in this audit are: replace `//zgo.at/count.js` with `//gc.zgo.at/count.js` on the JavaScript API, path and skip-path pages; replace the FAQ's curly quotes with ASCII quotes; add `img-src https://MYCODE.goatcounter.com/count` to the CSP page and link it to the pixel fallback note; reconcile the CSV Screen size text with the width-only latest payload; fix the "of" typo on the CSV page; and state plainly that the unversioned script carries no published SRI hash.

The [audit dataset](https://plainreference.com/data/goatcounter-help-center-audit-2026-12.json) records the exact pages behind each finding so a maintainer can verify them against production URLs.

## Machine-readable data

- [goatcounter-help-center-audit-2026-12.csv](https://plainreference.com/data/goatcounter-help-center-audit-2026-12.csv) (text/csv, 29 rows, 2530 bytes, sha256:88dfbc89f2ff150ac9cc27368f3ffa48d20a9ead8d62c251503fd2c4dda9babb)
- [goatcounter-help-center-audit-2026-12.json](https://plainreference.com/data/goatcounter-help-center-audit-2026-12.json) (application/json, 5895 bytes, sha256:88594578b86f2a0527ab7e898e42c38cf49b6423f143e38d91ccea6689ed74e5)

## Sources

1. [GoatCounter help: Getting started](https://www.goatcounter.com/help/start)
2. [GoatCounter help: Visitor counter](https://www.goatcounter.com/help/visitor-counter)
3. [GoatCounter help: Events](https://www.goatcounter.com/help/events)
4. [GoatCounter /docs endpoint (404)](https://www.goatcounter.com/docs)
5. [GoatCounter /llms.txt endpoint (404)](https://www.goatcounter.com/llms.txt)
6. [GoatCounter help: JavaScript API](https://www.goatcounter.com/help/js)
7. [GoatCounter help: Control the path that's sent to GoatCounter](https://www.goatcounter.com/help/path)
8. [GoatCounter help: Prevent tracking specific paths](https://www.goatcounter.com/help/skip-path)
9. [GoatCounter help: Content-Security-Policy](https://www.goatcounter.com/help/csp)
10. [GoatCounter help: Tracking pixel](https://www.goatcounter.com/help/pixel)
11. [GoatCounter help: CSV exports](https://www.goatcounter.com/help/export)
12. [GoatCounter help: JSON exports](https://www.goatcounter.com/help/export-json)
13. [GoatCounter help: Use SRI with count.js](https://www.goatcounter.com/help/countjs-versions)
14. [GoatCounter help: FAQ](https://www.goatcounter.com/help/faq)
15. [GoatCounter help: Privacy policy](https://www.goatcounter.com/help/privacy)
16. [GoatCounter contact](https://www.goatcounter.com/contact)
17. [Martin Tournoij's personal site (arp242.net)](https://arp242.net/)
18. [Live unversioned count.js](https://gc.zgo.at/count.js)
19. [zgo.at/count.js endpoint](https://zgo.at/count.js)

## Cite this page

PlainReference. "GoatCounter help center audit: wrong count.js host, CSP gap." Published 2026-12-31. https://plainreference.com/articles/goatcounter-help-center-audit/
