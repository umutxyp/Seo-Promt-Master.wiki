# Audit Tool (seo-audit.mjs)

`tools/seo-audit.mjs` is the part of SEO Prompt Master that runs instead of reasoning. It requests your robots.txt, sitemap and pages like a crawler does, checks what comes back against the rules in `docs/`, and computes an SEO Score and a GEO Score out of 100.

- Zero dependencies, one file, Node.js 18+.
- Works against production, staging or a local build.
- Exits with code `1` when a P1 finding is open (or a P2, with `--fail-on P2`), so it can gate a deploy.

---

## Usage

```bash
# No clone needed
npx github:umutxyp/Seo-Promt-Master --url https://example.com

# From a clone
node tools/seo-audit.mjs --url https://example.com

# Bigger sample, both report formats
node tools/seo-audit.mjs --url https://example.com --max 80 --md report.md --json report.json

# A local build before it ships
node tools/seo-audit.mjs --url http://localhost:3000 --max 20

# Your own staging server with a self-signed certificate: trust that certificate (checks stay on)
NODE_EXTRA_CA_CERTS=staging-cert.pem node tools/seo-audit.mjs --url https://staging.example

# ...or turn certificate checks off for the whole run (the report says so)
node tools/seo-audit.mjs --url https://staging.example --insecure

# Probe your own templates for soft 404s
node tools/seo-audit.mjs --url https://example.com --404-paths "/blog /products /u"

# Inside a project where install.sh was run
node .seo-prompt-master/tools/seo-audit.mjs --url https://example.com --max 25 --md seo-report.md
```

All flags and defaults are in [Configuration](Configuration#seo-auditmjs-flags).

> **Note:** TLS certificates are verified by default, so a self-signed certificate is refused. `NODE_EXTRA_CA_CERTS` (that server's certificate or its CA) is the way to audit your own staging server with checks still on. `--insecure` turns verification off for every host the run touches, a sitemap or redirect on another host included; the tool then warns on standard error and the report records it. See [Configuration › TLS certificates](Configuration#tls-certificates).

---

## What happens during a run

1. **robots.txt** is fetched and parsed into groups, then resolved for 30 crawlers.
2. **Host consolidation** is probed: the `http://` version and the `www` or bare twin of your host. This step is skipped for `localhost`, IP addresses and URLs with an explicit port.
3. **Sitemaps** are read: every `Sitemap:` line in robots.txt, or `/sitemap.xml` if there is none. Sitemap indexes are followed and `.xml.gz` files are unpacked, up to 25 files. Only URLs on the same origin are kept.
4. **Sampling:** up to `--max` pages in total. The homepage comes first, then pages taken *across* the sitemap with a fixed stride rather than from its head. The first N entries of a catalogue are usually one template and would hide every other.
5. **Each page is audited.** If the homepage redirects to the same site (to a locale, for example), the redirect is followed so the real homepage still gets audited.
6. **Cross-page checks** run once all pages are in: hreflang reciprocity, duplicate titles and descriptions, and canonical targets.
7. **Soft-404 probes:** for `/`, every `--404-paths` root and up to six first path segments seen in the crawl, it requests `<root>/seo-audit-nonexistent-<id>` and expects anything but `200`. Redirects are followed, so a redirect to a page that answers `200` also counts as a soft 404.
8. **Scores** are computed and the report is printed or written.

---

## The crawler access matrix

robots.txt is resolved per **RFC 9309**, the way crawlers really read it:

- A crawler obeys exactly **one group**: its most specific user-agent match (merged if the same name appears in several groups). `*` is only a fallback.
- Paths are prefix matches with `*` and `$` wildcards.
- The **longest** matching rule wins, and `Allow` wins a tie.
- **Applebot** falls back to the Googlebot group when it has no group of its own, as Apple documents.

The report then shows, for each crawler, whether it may fetch your homepage and which group decided it.

| Kind | Crawlers | If blocked |
|---|---|---|
| **Search engines (8)** | Googlebot, Bingbot, YandexBot, Applebot, DuckDuckBot, Baiduspider, Yeti (Naver), SeznamBot | Googlebot or Bingbot: **P1**. Others: P3 ("fine if deliberate") |
| **AI training (8)** | GPTBot, Google-Extended, Applebot-Extended, Meta-ExternalAgent, Amazonbot, CCBot, Bytespider, and Anthropic's training crawler | Not a defect: a policy decision |
| **AI search (4)** | OAI-SearchBot, PerplexityBot, DuckAssistBot, and Anthropic's search crawler | Not a defect, but that product will not cite you |
| **AI, user-triggered (4)** | ChatGPT-User, Perplexity-User, MistralAI-User, and Anthropic's user-triggered fetcher | Not a defect: a policy decision |

The exact robots.txt token for every crawler is printed in the report's matrix.

A site counts as having an **AI-crawler policy** when robots.txt has an explicit group for at least one AI crawler, a `Content-Signal:` line, or an AIPREF `User-agent: __usage_ai-training` group. Without either, you get a P3 under GEO.

> **Note:** Bing honours `Crawl-delay` and Google ignores it. A Bingbot `Crawl-delay` of 10 seconds or more is flagged, because 10 s caps Bing at 8,640 URLs a day. Bing also applies a `Crawl-delay` from the `User-agent: *` group when its own group has none, and the tool reads it there too.

---

## What it checks

Every finding has a severity, a `docs/` rule and a category. **P1** means the page may not be indexed at all, **P2** means indexed but misrepresented, **P3** is hygiene.

### Site level

| Check | Severity | Rule |
|---|---|---|
| robots.txt returns 5xx, 429 or no response | P1 | `docs/12` |
| robots.txt returns another non-200 status (other 4xx) | P2 | `docs/12` |
| robots.txt is an HTML page (usually an SPA fallback) | P2 | `docs/12` |
| robots.txt larger than 500 KiB | P2 | `docs/12` |
| No `Sitemap:` line in robots.txt | P3 | `docs/06` |
| `Sitemap:` line that is not an absolute URL | P2 | `docs/06` |
| Googlebot blocked from the homepage | P1 | `docs/12` |
| Bingbot blocked from the homepage | P1 | `docs/18` |
| Another search engine blocked from the homepage | P3 | `docs/18` |
| Bingbot `Crawl-delay` of 10 or more | P3 | `docs/18` |
| No explicit position on AI crawlers | P3 (GEO) | `docs/10` |
| A sitemap that does not return 200 | P2 | `docs/06` |
| More than 50,000 URLs in one sitemap file | P2 | `docs/06` |
| `<priority>` or `<changefreq>` present (Google ignores them) | P3 | `docs/06` |
| `<lastmod>` values that are not W3C datetimes | P3 | `docs/06` |
| More than 20 entries all sharing one `lastmod` date | P3 | `docs/06` |
| No sitemap URLs found (only the homepage is audited) | P2 | `docs/06` |
| Audited origin is `http://` | P2 | `docs/01` |
| `http://` serves 200 instead of redirecting | P2 | `docs/01` |
| `http://` redirects with something other than 301/308 | P3 | `docs/01` |
| Both `www` and bare host serve 200 | P2 | `docs/01` |
| Soft 404: a made-up URL under a template answers 200 | P1 (P3 if it is `noindex`) | `docs/13` |
| Pages answered with a bot-protection challenge (reported once) | P2 | `docs/12` |
| Homepage has no `Organization`/`Person` entity, or it has no `sameAs` | P3 (GEO) | `docs/10` |

### Page level

| Area | Check | Severity | Rule |
|---|---|---|---|
| Status | Page returns a non-200 status | P1 | `docs/13` |
| Status | Sitemap URL redirects | P2 | `docs/13` |
| Status | Homepage answers 302/307 (temporary) | P3 | `docs/01` |
| Indexability | URL disallowed for Googlebot by robots.txt | P1 | `docs/12` |
| Indexability | `noindex` for Google (robots meta, `googlebot` meta **or** `X-Robots-Tag` header) | P1 | `docs/01` |
| Indexability | `noindex` for Bing only | P2 | `docs/18` |
| Canonical | Missing `rel=canonical` | P2 | `docs/01` |
| Canonical | Several different canonicals on one page | P2 | `docs/13` |
| Canonical | Relative canonical URL | P2 | `docs/01` |
| Canonical | Canonical points at another URL | P3 | `docs/01` |
| Metadata | No `<title>` | P2 | `docs/01` |
| Metadata | Title longer than 70 characters | P3 | `docs/01` |
| Metadata | No meta description, or longer than 200 characters | P3 | `docs/01` |
| Metadata | Open Graph missing `og:title` or `og:image` | P3 | `docs/01` |
| Metadata | `<title>` streamed after `</head>` | P3 | `docs/05` |
| Language | No `<html lang>` | P3 | `docs/18` |
| Mobile | No `<meta name="viewport">` | P3 | `docs/05` |
| AI answers | `nosnippet` or `max-snippet:0` for Google | P3 (GEO) | `docs/10` |
| AI answers | `noarchive` or `nocache` for Bing | P3 (GEO) | `docs/18` |
| Headings | No `<h1>`, several `<h1>`, or a skipped heading level | P3 | `docs/04` |
| Rendering | Raw HTML does not contain the page's own subject (under 200 words) | P2 | `docs/05` |
| Rendering | Under 120 words of server-rendered content | P3 | `docs/14` |
| Rendering | robots.txt blocks a script or stylesheet the page needs | P1 | `docs/05` |
| Images | Images without an `alt` attribute | P3 | `docs/07` |
| Images | Images with neither width/height nor a CSS-reserved box | P3 | `docs/07` |
| Images | First homepage image is `loading="lazy"` | P3 | `docs/05` |
| Structured data | A JSON-LD block does not parse | P2 | `docs/08` |
| Structured data | No JSON-LD at all, or a node without `@type` | P3 | `docs/08` |
| Structured data | `aggregateRating` with no rating count, or no `ratingValue` | P2 | `docs/08` |
| Structured data | `Product` with none of `offers`, `review`, `aggregateRating` | P2 | `docs/08` |
| Structured data | `BreadcrumbList` without `itemListElement` | P2 | `docs/08` |
| Links | No crawlable internal `<a href>` links | P2 | `docs/04` |

### Across pages

| Check | Severity | Rule |
|---|---|---|
| hreflang points to a fetched page that does not point back (one-way set) | P1 | `docs/02` |
| Invalid hreflang code (for example an underscore instead of a hyphen) | P2 | `docs/02` |
| hreflang `href` not absolute | P2 | `docs/02` |
| hreflang set does not include the page itself | P2 | `docs/02` |
| No `x-default` in the set | P3 | `docs/02` |
| Several pages share one title | P2 | `docs/01` |
| More than two pages share one meta description | P3 | `docs/01` |
| Canonical points at a URL that redirects, errors or is `noindex` | P2 | `docs/13` |

---

## How it reads a page

- **No browser, no JavaScript.** It reads the raw HTML that the server sends, just as most AI crawlers do. That is why it can tell you when a page's content only arrives with JavaScript.
- **Markup is split the way a browser splits it.** Comments, scripts and styles are removed from the page text, whichever opens first: a commented-out `<script>` is a comment, and `<!--` inside a script is script. An end tag may have whitespace or attributes before its `>` (`</script >` closes a script). The names of these tags (and of `noscript`, `title`, `head` and inline `svg`) end at whitespace, `/` or `>`, as in a browser, so `<title-bar>` is neither the title nor removed, and a `"</script-x>"` string does not close a script. A comment, script, style, `noscript` or `title` left open runs to the end of the document.
- **Character references are decoded once**, numeric ones included: `&amp;lt;` is the text `&lt;`, not `<`.
- **Metadata is read from the whole document**, not only `<head>`. Frameworks that stream (Next.js 15+ among them) emit `<title>` and canonicals later; the tool still finds them, and reports the streaming itself as a P3 because bots that stop at `</head>` see an untitled page.
- **Inline SVG `<title>` is ignored**, so an icon cannot pose as the page title.
- **`data-src` is not mistaken for `src`**: a lazy-loader placeholder is not the image.
- **Images sized by CSS are not flagged.** Classes like `size-full`, `w-full`, `h-full`, `inset-0`, `aspect-*`, `object-cover`/`object-contain`, or inline `width`/`height`/`aspect-ratio` styles count as a reserved box.
- **Very short subjects are not judged.** If a page's subject (its `<h1>`, or its title when there is no `<h1>`) has fewer than four meaningful characters (after removing marks, punctuation and symbols), the rendering check skips it instead of guessing.
- **`noindex` is read the way Google reads it:** from the robots meta, the crawler-specific meta and the `X-Robots-Tag` header, including directives scoped to one crawler (`googlebot: noindex`).

### Bot protection

If a page answers `403`, `429` or `503` with a Cloudflare, Akamai, Imperva, DataDome or similar challenge, it is recorded once as a site-level P2 and **not scored**. A challenge served to a datacenter IP says nothing about what verified Googlebot gets. See [Troubleshooting](Troubleshooting#n-urls-answered-this-tool-with-a-bot-protection-challenge).

---

## What it deliberately cannot see

| Not measured | Why | Where to look instead |
|---|---|---|
| Content quality and E-E-A-T | Needs a human reader | `docs/14`, the [on-page prompts](Prompt-Library#03--on-page--content) |
| Off-page authority and backlinks | Not visible from your own pages | `docs/17` |
| Real Core Web Vitals | Field data comes from CrUX, not from fetching a page | `docs/05`, Phase 5 of the [Agent Workflow](Agent-Workflow) |

A high score means the technical foundation is sound, not that the site will rank.

---

Next: [Reading the Report](Reading-the-Report) · [Smoke Test](Smoke-Test) · [Deployment](Deployment)
