# Reading the Report

Every run of the [audit tool](Audit-Tool) produces the same structure, whether you read it in the terminal, in a Markdown file (`--md`) or as JSON (`--json`). This page explains each part and how the numbers are computed.

![Anatomy of a seo-audit report, using real output from the repository's broken test fixture](images/report-anatomy.png)

*The example above is real output from `tests/fixtures.mjs`, the deliberately broken site the tool is tested against.*

---

## 1. The summary line

For example (the healthy test fixture, with its local address replaced):

```text
https://example.com — SEO Score 99/100 · GEO Score 100/100  ·  P1 0  P2 0  P3 1  ·  3 pages, 3 sitemap URLs, 0s
```

Origin, both scores, the number of open findings per severity, pages fetched, URLs found in the sitemap, and run time. It is always printed, even with `--quiet`.

> **Note:** If the server refused the tool's own user agent (401, 403, 429, a challenge or a dropped connection), the Markdown report opens with **The server refused this tool's user agent**, and the JSON report has `ownUserAgentRefused`. The scores are then not meaningful, because the refused pages were not audited. The tool does not disguise itself to get past the block; on your own site, allow it in the WAF or pass `--user-agent`.

> **Note:** If TLS certificates were not verified in the run (`--insecure`, or `NODE_TLS_REJECT_UNAUTHORIZED=0` in the environment), the Markdown report's header line ends with **TLS certificates were not verified** and the JSON report has `"tlsVerified": false`. The summary line does not show it; the warning for it goes to standard error. See [Configuration › TLS certificates](Configuration#tls-certificates).

## 2. Severities

| Severity | Meaning | What to do |
|---|---|---|
| **P1** | Crawl or index blocker: the page may not be indexed at all | Fix before anything else. A P1 caps that page's score at 60. |
| **P2** | Indexed, but misrepresented (wrong canonical, broken structured data, content only rendered by JavaScript…) | Fix next |
| **P3** | Hygiene and polish | Batch these, starting with shared components |

Every finding names its rule (`docs/13`, for example). Open that doc in the [knowledge base](Knowledge-Base) to see the rule and its official source.

## 3. The SEO Score

A technical search-readiness score from 0 to 100, computed from the findings (the `docs/11` rubric made executable):

1. **Each fetched page starts at 100.** Every P2 on that page costs 6 points and every P3 costs 2.
2. **A P1 caps the page at 60.** A blocker means the page may not be indexed, so polish elsewhere cannot buy the points back.
3. **The page scores are averaged.**
4. **Site-level findings** (robots.txt, sitemap, host, soft-404 probes and so on, plus findings on URLs that could not be scored, such as a sitemap URL that redirects or errors) are then subtracted from the average: 12 per P1, 5 per P2, 1 per P3.
5. The result is rounded and kept between 0 and 100.

Findings in the GEO category never count against the SEO Score.

### Where the points went

The report breaks the lost points down by `docs/11` category, so you can see what to fix for the biggest gain:

| Category | What it covers |
|---|---|
| Indexability & crawl foundation | robots, `noindex`, canonicals, status codes, sitemap, host consolidation |
| Rendering & mobile parity | content in raw HTML, soft 404s, blocked JS/CSS, viewport, streamed metadata |
| Structured data | JSON-LD validity and policy |
| Metadata quality | titles, descriptions, Open Graph, duplicates |
| Internationalization | hreflang, `<html lang>` |
| Headings, semantics & links | `<h1>`, heading levels, crawlable internal links |
| Images | `alt`, dimensions, lazy-loading of the first image |

> **Note:** Core Web Vitals are not part of this number. They come from CrUX field data, not from fetching a page (`docs/05`), and are reported in their own section right below the score.

### Real-user Core Web Vitals

Below the score, the report shows the 75th-percentile LCP, INP and CLS of real Chrome users (phone), for the homepage or, when it has too little traffic, the whole origin. The data comes from the CrUX API when `CRUX_API_KEY` is set, and otherwise from PageSpeed Insights without a key, whose shared quota is often used up. A poor metric is a P2 finding and a needs-improvement one a P3, using the thresholds in `docs/05` (LCP 2.5 s / 4 s, INP 200 ms / 500 ms, CLS 0.1 / 0.25). These findings never change the SEO Score.

When there is no data, the section says why: not enough Chrome users, a local or private origin (never sent to Google), the quota, or `--no-field-data`.

The same block gives the median server response time (time to headers) over the pages fetched, as context for crawl capacity (`docs/12`), and how many internal link targets were checked.

## 4. The GEO Score

Readiness for AI answer engines, one score per site, from the six rows of the `docs/11` GEO rubric:

| Row | Max | How the tool scores it |
|---|---:|---|
| AI crawler configuration | 20 | 20 if robots.txt has explicit AI user-agent groups or a `Content-Signal:` line, otherwise 0 |
| Extractable rendering | 20 | Share of pages whose own subject is in the raw HTML |
| Extractable content structure *(heuristic)* | 15 | Share of pages with at least two `h2`/`h3` and at least one list or table |
| Entity authority | 20 | Homepage JSON-LD: an `Organization`/`Person`-type entity (8), with `sameAs` links (8), plus a `WebSite` node (4) |
| Classic-SEO prerequisite | 15 | `round(SEO Score × 0.15)`, because AI answers draw on pages that already rank |
| No wasted/counterproductive GEO effort *(heuristic)* | 10 | Awarded provisionally; fetching pages cannot prove it |

**GEO cap:** the GEO Score is capped at 60 when robots.txt takes no explicit position on AI crawlers, or when the homepage's subject is not in its server-rendered HTML.

Rows marked *heuristic* are estimates the tool cannot measure exactly. They are labelled, not hidden, and the GEO Score is always shown as "provisional — automated".

## 5. Coverage: final or provisional

If the sitemap has more URLs than were sampled, the score is labelled **provisional** with the numbers, for example `provisional — 40/1200 sitemap URLs sampled`. Raise `--max` for wider coverage. The `docs/11` rules say a score built on partial coverage must never be presented as final.

## 6. The crawler access table

For each of the 30 crawlers: its kind, who uses it, whether robots.txt lets it fetch your homepage, the robots.txt group that decided it (with any `Crawl-delay`), and, for the 16 probed ones, what the server actually answered when the homepage was requested with that crawler's user agent (**Live UA probe**, for example `✅ 200` or `⛔ 403`).

- A **search engine** marked blocked is almost always a bug. Bingbot blocked also means DuckDuckGo, Yahoo and Copilot lose the site.
- An **AI training** crawler marked blocked is a legitimate choice.
- An **AI search** crawler marked blocked means that product will not cite you. Make each decision on purpose (`docs/10`).

If robots.txt answered with a 4xx, every crawler is treated as allowed and the report says so. If it answered 5xx, 429 or nothing at all, no access is resolved: that is a P1, because Google stops crawling the site.

The live column shows what the server does with a *user agent*, from the machine that ran the tool. It cannot show what the real crawler, coming from its own verified IPs, receives: a WAF that refuses a spoofed Googlebot is doing its job. Confirm a ⛔ for a search engine with its URL inspection tool. See [Audit Tool › The live crawler probe](Audit-Tool#the-live-crawler-probe).

## 7. Findings

Findings are listed under **P1 — blockers**, **P2 — misrepresentation** and **P3 — hygiene**. Findings with the same message are grouped: the report shows up to six locations and then "+N more". Each group ends with its rule and category, for example `Rule: docs/13 · Indexability & crawl foundation`.

## 8. Pages fetched

The last section lists every page with its status code and title. Pages that answered with a bot-protection challenge are marked `(bot challenge — not audited)`.

---

## The JSON report

`--json report.json` writes the same data in a form other tools can read:

| Field | Contents |
|---|---|
| `tool` | Tool version |
| `userAgent` | The user agent the tool sent |
| `rateLimit` | `responses429`, `recoveredByRetry`, `stillLimited`, `robotsTxtLimited`, `delayMs` (`requested`, `final`): what the run saw of the server's rate limiting |
| `robotsStatus` | The status robots.txt finally answered with (after up to 5 redirects), `0` for no answer |
| `robotsUnreachable` | `true` when robots.txt answered 5xx, 429 or nothing: Google stops crawling the site in that state, so no crawler access is resolved |
| `ownUserAgentRefused` | `null`, or how the server refused that user agent: the status code (`403`, `429`…; `200` for a challenge page) or `"a dropped connection"` |
| `origin` | Audited origin |
| `generatedAt`, `durationMs` | When it ran and how long it took |
| `tlsVerified` | `true` when TLS certificates were verified; `false` when the run had checks off (`--insecure`, or `NODE_TLS_REJECT_UNAUTHORIZED=0` in the environment) |
| `pagesFetched`, `sitemapUrlCount`, `sitemapUrlsVisited` | Coverage numbers |
| `score` | `total`, `pagesScored`, `pagesCappedByP1`, `sitePenalty`, `breakdown[]` (category, P1, P2, P3, pointsLost) |
| `geo` | `total`, `rows[]` (category, max, points, basis, heuristic), `capped` |
| `contentSignal` | The `Content-Signal:` value from robots.txt, if any |
| `crawlers[]` | name, kind, engine, `via` (deciding group), `explicit`, `allowedRoot`, `crawlDelay`, `live` (the probe result, or `null`) |
| `liveProbe` | `browserStatus`, `browserChallenged`, `results` (each probed crawler's answer, also when robots.txt is not a 200 and the crawler table is empty); `null` when the probe was skipped |
| `fieldData` | `status` (`ok`, `none`, `skipped`, `unavailable`), `source`, `scope` (`url` or `origin`), `LCP`, `INP`, `CLS` (p75), or a `note` saying why there is no data |
| `linksChecked` | Internal link targets requested |
| `medianResponseMs` | Median time to headers over the pages fetched |
| `findings[]` | `severity`, `doc`, `category`, `where`, `message`, `evidence` |
| `pages[]` | `path`, `status`, `challenged`, `title`, `canonical`, `words` |

---

## What the scores are not

Both are **technical readiness** scores. Backlinks, content quality and competition are out of scope and are not measured. A high score means the foundation is sound, not a ranking or traffic guarantee. The report says this every time.

Want the report turned into a plan? Use the **"Explain my seo-audit report"** prompt in the [Prompt Library](Prompt-Library#01--start-here).
