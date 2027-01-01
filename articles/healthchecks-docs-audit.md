# Healthchecks.io docs audit: Monitor.io rebrand and missing env vars

> An audit of 36 Healthchecks.io docs pages found stale Cronitor and Sentry pricing, five env vars missing from the list, a dead GitHub link and Django version drift.

Published: 2027-01-01
Fact-checked against sources: 2027-01-01
Tags: dev-tools, web-indexing
Canonical: https://plainreference.com/articles/healthchecks-docs-audit/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

Healthchecks.io publishes 36 documentation URLs linked from its docs navigation. On January 1, 2027, all 36 returned HTTP 200 after redirects. Six pages carry an observable issue: two comparison pages quote pricing that no longer matches the live vendor pages, the server configuration page omits five environment variables read by the current source code, the self-hosted overview names Django 6.0 while the repository pins Django 6.1.4, the third-party resources page links a GitHub repository that returns 404, and the site has no llms.txt route.

Here is what the audit found, with the public evidence behind each finding.

## Scope, method and downloadable audit table

The audit covered the 36 URLs linked from the docs navigation on https://healthchecks.io/docs/. Every page was fetched on January 1, 2027, and each returned HTTP 200 after redirects. The raw docs root URL without a trailing slash, https://healthchecks.io/docs, answered 301 to https://healthchecks.io/docs/.

Across the 36 pages I found 45 unique root-relative internal URLs; all 45 returned HTTP 200. I also found 84 absolute external URLs. Of those, 79 returned HTTP 200 (including https://status.healthchecks.io/, which answered 302 to https://status.healthchecks.io/en/ before a 200), three answered 403 to a plain fetch (https://grafana.com/, https://sentry.io and https://sentry.io/pricing/), one answered 404 (https://github.com/binarybucks/restic-tools), and one is the documented local example http://localhost:8000, which cannot resolve from outside a machine. The Sentry pricing page that answered 403 to curl was loaded separately in Chrome and read on January 1, 2027.

The audit dataset is downloadable as JSON: [healthchecks-docs-audit-2027-01.json](https://plainreference.com/data/healthchecks-docs-audit-2027-01.json). It records page slug, URL, H1 heading, HTTP status, body word count and a flag for each observed issue. The six flagged pages are healthchecks_cronitor_comparison, healthchecks_sentry_comparison, self_hosted_configuration, self_hosted, resources and index. For a similar teardown of another analytics docs set, see the [Plausible docs audit](https://plainreference.com/articles/plausible-docs-audit/).

## Cronitor comparison rows conflict with the Monitor.io rebrand and pricing

The page https://healthchecks.io/docs/healthchecks_cronitor_comparison/ is titled "Healthchecks.io Compared to Cronitor". Its opening says Cronitor "is another popular cron job and periodic task monitoring service. In addition to cron job monitoring, Cronitor also offers active website uptime monitoring and hosted status pages."

On January 1, 2027, https://cronitor.io/ answered 301 to https://monitor.io/, and https://cronitor.io/pricing answered 301 to https://monitor.io/pricing. The live Monitor.io pricing page displays the announcement "Cronitor is now Monitor.io. Same team, same platform." The Healthchecks comparison page still calls the product Cronitor throughout and still links its pricing column to cronitor.io/pricing.

Several rows in that comparison table do not match the live Monitor.io pricing page:

- The row "Number of checks (monitors) when paying $20/mo" gives Healthchecks.io 100 and Cronitor 7. Monitor.io's live pricing lists a Business plan at "$2 /monitor per month" with unlimited monitors, and no $20-per-month tier capped at 7 monitors appears on the page. The free-plan row, "Number of checks (monitors) in the free plan" with Healthchecks.io 20 and Cronitor 5, still matches Monitor.io's Hacker plan, which lists 5 monitors free. The Cronitor column also has "$25 per page" for public status pages under "Public status pages", and Monitor.io's live pricing still lists branded status pages at $25 per month per page.
- The "Team access" row shows Cronitor with "$5/user". Monitor.io's live pricing lists dashboard users as 1 on Hacker, Unlimited on Business and Unlimited on Enterprise. The $5/user figure no longer appears.
- The "SAML SSO" row shows Healthchecks.io as not supported and Cronitor with "$5/user". Monitor.io's live pricing lists "SSO and SCIM added when SAML or SCIM is set up" at $100/mo on Business, marked unavailable on Hacker and included on Enterprise.

Concrete fixes for this page: rename Cronitor to Monitor.io in the heading, intro and column labels; point the pricing link at monitor.io/pricing; replace the $20/mo row with the live Business plan structure of $2/monitor per month with unlimited monitors; replace the $5/user team access row with the live user counts; replace the $5/user SAML SSO row with the $100/mo SSO and SCIM add-on on Business; and keep the free-plan monitor count and branded status page price, which still match.

## Sentry comparison rows conflict with live Sentry pricing

The page https://healthchecks.io/docs/healthchecks_sentry_comparison/ is titled "Healthchecks.io Compared to Sentry". Its intro says Sentry "is a popular error tracking and performance monitoring platform. Since 2023, Sentry also offers cron job monitoring."

The live Sentry pricing page I read in Chrome on January 1, 2027 lists four plans: Developer free, Team at $29/mo billed monthly or $26/mo billed annually, Business at $89/mo billed monthly or $80/mo billed annually, and Enterprise via contact sales. Cron monitors included are 1 on Developer, 1 on Team and 1 on Business, with additional cron monitors listed "From $0.78/monitor".

- The row "Number of checks (crons) when paying $20/mo" gives Healthchecks.io 100 and Sentry 26. No $20/mo Sentry plan appears on the live pricing page. The lowest paid plan is Team at $29/mo billed monthly, or $26/mo billed annually, and it includes 1 cron monitor rather than 26; extra monitors start at $0.78 each.
- The free-plan row "Number of checks (crons) in the free plan" gives Sentry 1, which matches the Developer plan's 1 included cron monitor.
- The row "Log of received events" gives Sentry "30 day retention (free)" and "90 day retention (paid)". On the live pricing page, the Insights lookback feature is unavailable on Developer, 30 days on Team and 90 days on Business. So the free Developer plan lists no lookback window, 30 days belongs to the paid Team plan, and 90 days belongs to Business.
- The "SAML SSO" row gives Sentry "(Business plan or higher)", which still matches the live feature table where SAML and SCIM appears on Business and Enterprise and not on Developer or Team.

Concrete fixes for this page: replace the $20/mo comparison row with the live Team and Business monthly and annual prices and the "From $0.78/monitor" figure; rewrite the retention row as Developer none, Team 30 days and Business 90 days; and keep the free cron count and SAML SSO row.

## Server Configuration omits five environment variables read by the source code

The page https://healthchecks.io/docs/self_hosted_configuration/ says "Healthchecks prepares its configuration in hc/settings.py. It reads configuration from environment variables. Below is a list of environment variables it reads and uses."

I fetched https://raw.githubusercontent.com/healthchecks/healthchecks/master/hc/settings.py on January 1, 2027. The settings file reads 91 base environment variable names. Five of those names do not appear anywhere on the Server Configuration page:

- METRICS_KEY, read as `METRICS_KEY = os.getenv("METRICS_KEY")`.
- SUPPORT_EMAIL, read as `SUPPORT_EMAIL = os.getenv("SUPPORT_EMAIL")`.
- STATSD_HOST, read as `STATSD_HOST = os.getenv("STATSD_HOST")`, next to the comment "To enable statsd metric collection, set STATSD_HOST=\"host:hostport\"".
- USE_GZIP_MIDDLEWARE, checked with `envbool("USE_GZIP_MIDDLEWARE", "False")`.
- EMAIL_MAIL_FROM_TMPL, read as `EMAIL_MAIL_FROM_TMPL = os.getenv("EMAIL_MAIL_FROM_TMPL", "")`.

The page does document many related names, including the _FILE variants for secrets, so this is a list-completeness gap rather than a missing section. Concrete fix: add the five variables to the list with their defaults and effects, especially METRICS_KEY and SUPPORT_EMAIL, which change production behavior and are currently invisible to self-hosters.

## Self-Hosted overview names Django 6.0 while the repository pins Django 6.1.4

The page https://healthchecks.io/docs/self_hosted/ tells self-hosters the building blocks are "Python 3.12+ Django 6.0 PostgreSQL or MySQL". On January 1, 2027, https://raw.githubusercontent.com/healthchecks/healthchecks/master/requirements.txt pins `Django[argon2]==6.1.4`, and https://raw.githubusercontent.com/healthchecks/healthchecks/master/Dockerfile starts from `python:3.14.11-slim-trixie`. The Self-Hosted page lists Python 3.12+ while the Dockerfile uses Python 3.14.11. The Django line is stale.

Concrete fix: change "Django 6.0" to "Django 6.1" on the Self-Hosted page, and note that the official Dockerfile builds on Python 3.14.11.

## Third-Party Resources links a GitHub repository that returns 404

The page https://healthchecks.io/docs/resources/ lists the repository binarybucks/restic-tools as a wrapper around restic backup with Healthchecks.io support. Its link to https://github.com/binarybucks/restic-tools answered 404 on January 1, 2027, and the GitHub API endpoint https://api.github.com/repos/binarybucks/restic-tools returned the message "Not Found". This was the only 404 among the 84 absolute external URLs linked from the docs pages.

Concrete fix: remove the row or replace it with a repository that exists today, then rerun the external-link check.

## No llms.txt route and a redirecting docs root

https://healthchecks.io/llms.txt answered 404 on January 1, 2027, and https://healthchecks.io/docs/llms.txt answered 404 as well. The root https://healthchecks.io/robots.txt answered 200. By contrast, https://monitor.io/llms.txt answered 200 and opens with "# Monitor.io" and an "Agent quick start" link to https://monitor.io/docs/agents.md. The docs root also redirects: raw https://healthchecks.io/docs answered 301 to https://healthchecks.io/docs/, which returned 200.

Concrete fix: publish /llms.txt or /docs/llms.txt listing the 36 docs pages with short descriptions and links to markdown twins of the main guides, and use trailing-slash /docs/ links everywhere so crawlers and agents do not hit the 301.

## What checks out

Not every row is stale. Healthchecks.io's own pricing page, https://healthchecks.io/pricing/, lists Hobbyist at $0/mo with 20 jobs, Supporter at $5/mo with 20 jobs, Business at $20/mo with 100 jobs and 1000 log entries, and Business Plus at $80/mo with 1000 jobs. The comparison tables' Healthchecks.io columns match those figures where checked, including 20 jobs free, 100 jobs at $20/mo and 100 log entries free versus 1000 paid.

The Management API v3 page at https://healthchecks.io/docs/api/ is live, and a GET to https://healthchecks.io/api/v3/checks/ answered 401 with `{"error": "missing api key"}`, confirming the endpoint exists and requires authentication. The ping domain https://hc-ping.com/ answered 301 to https://healthchecks.io/, and https://hc-ping.com/ping/00000000-0000-0000-0000-000000000000 answered 400, confirming the ping host is live. Internal navigation is intact: all 45 root-relative internal URLs returned 200.

## Who maintains the docs

On https://healthchecks.io/about/, the site states: "Healthchecks.io is a product of SIA Monkey See Monkey Do, currently a one-man software and consulting company. The one man is Pēteris Caune, a long time Python developer from Valmiera, Latvia." The same page lists "Contact Email: contact@healthchecks.io" and a Mastodon handle @healthchecks_io@fosstodon.org. The About page footer carries "© 2015-2027 SIA Monkey See Monkey Do".

## PlainReference offer and fix list

PlainReference offers a $500 audit plus a three-document fix pilot for documentation sets like this one, or a $2,000/month retainer at up to 12 hours per week. The concrete fixes visible in this audit are: update the Cronitor comparison page for the Monitor.io rebrand and live $2/monitor, unlimited-user and $100/mo SSO and SCIM pricing; update the Sentry comparison page for the Team and Business prices, 1 included cron monitor per plan, "$0.78/monitor" extras and the Developer/Team/Business retention split; add METRICS_KEY, SUPPORT_EMAIL, STATSD_HOST, USE_GZIP_MIDDLEWARE and EMAIL_MAIL_FROM_TMPL to Server Configuration; change Django 6.0 to Django 6.1 on Self-Hosted; remove or replace the 404 binarybucks/restic-tools link; and publish an llms.txt route with trailing-slash docs links. The [audit dataset](https://plainreference.com/data/healthchecks-docs-audit-2027-01.json) records the exact pages behind each finding.

## Machine-readable data

- [healthchecks-docs-audit-2027-01.json](https://plainreference.com/data/healthchecks-docs-audit-2027-01.json) (application/json, 8052 bytes, sha256:931c14cda477df2aa6658ee586a88b82e1fc149a50f63b4070b9bdb7cae7cbf9)

## Sources

1. [Healthchecks.io Documentation](https://healthchecks.io/docs/)
2. [Healthchecks.io Compared to Cronitor](https://healthchecks.io/docs/healthchecks_cronitor_comparison/)
3. [Healthchecks.io Compared to Sentry](https://healthchecks.io/docs/healthchecks_sentry_comparison/)
4. [Self-Hosted Healthchecks](https://healthchecks.io/docs/self_hosted/)
5. [Server Configuration](https://healthchecks.io/docs/self_hosted_configuration/)
6. [Third-Party Resources](https://healthchecks.io/docs/resources/)
7. [hc/settings.py on master](https://raw.githubusercontent.com/healthchecks/healthchecks/master/hc/settings.py)
8. [requirements.txt on master](https://raw.githubusercontent.com/healthchecks/healthchecks/master/requirements.txt)
9. [Dockerfile on master](https://raw.githubusercontent.com/healthchecks/healthchecks/master/Dockerfile)
10. [Monitor.io pricing](https://monitor.io/pricing)
11. [Sentry pricing](https://sentry.io/pricing/)
12. [Healthchecks.io pricing](https://healthchecks.io/pricing/)
13. [Healthchecks.io About](https://healthchecks.io/about/)
14. [Healthchecks.io audit dataset](https://plainreference.com/data/healthchecks-docs-audit-2027-01.json)

## Cite this page

PlainReference. "Healthchecks.io docs audit: Monitor.io rebrand and missing env vars." Published 2027-01-01. https://plainreference.com/articles/healthchecks-docs-audit/
