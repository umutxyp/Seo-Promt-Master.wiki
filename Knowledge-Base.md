# Knowledge Base

`docs/01`–`docs/18` is the **source of truth** for SEO Prompt Master. Every finding the audit tool reports and every recommendation the agent workflow makes points to one of these files. The rules are distilled from Google Search Central and web.dev, plus the official documentation of Bing, Yandex, Apple, Brave, DuckDuckGo and the AI crawler operators. The last full review was in **October 2026**; Google's ranking-update timeline in `docs/09` is tracked through the **November 2026 core update**.

Browse it in the repository: [`docs/README.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/README.md).

---

## The 18 docs

**01–11 are about the page itself.** 12–18 are about everything around it: whether a crawler reaches the page, which URL wins when several say the same thing, whether the content clears the quality bar, how you prove a change worked, and what to do during a migration or an incident.

| # | Doc | Covers |
|---|---|---|
| 01 | [Meta & Head](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/01-meta-and-head.md) | `<title>`, meta description, Open Graph, robots meta / `X-Robots-Tag`, canonical |
| 02 | [Internationalization](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/02-internationalization.md) | hreflang, `lang`, URL strategy, language detection, auto-redirect |
| 03 | [UGC, Forums & Blogs](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/03-ugc-forums-blogs.md) | `rel=ugc/sponsored/nofollow`, pagination, faceted navigation, moderation |
| 04 | [Page Structure](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/04-page-structure.md) | Headings, semantic HTML, internal linking, anchor text |
| 05 | [Rendering & Core Web Vitals](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/05-rendering-and-core-web-vitals.md) | SSR/SSG/CSR, JavaScript SEO, LCP/CLS/INP |
| 06 | [Sitemaps](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/06-sitemaps.md) | XML sitemap, sitemap index, size limits, `lastmod` |
| 07 | [Image SEO](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/07-image-seo.md) | Alt text, responsive images, lazy loading, image sitemaps |
| 08 | [Structured Data](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/08-structured-data.md) | JSON-LD, schema.org types, policies, validation |
| 09 | [2024–2026 Updates](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/09-2024-2026-updates.md) | Helpful Content, core and spam update timeline, measuring an update, Discover core updates, AI Overviews, Starter Guide changes |
| 10 | [AI Crawlers & GEO](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/10-ai-crawlers-and-geo.md) | robots.txt directives for AI crawlers (training, AI search, user-triggered), `Content-Signal:`, getting cited by AI answer engines |
| 11 | [SEO Score & GEO Score](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/11-scoring-rubric.md) | The deterministic 0–100 rubric, the P1-caps-the-page rule, the self-recheck requirement |
| 12 | [Crawling & robots.txt](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/12-crawling-and-robots.md) | RFC 9309 semantics, response-code behaviour, Google's crawlers, crawl budget, log analysis |
| 13 | [Indexing & duplicates](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/13-indexing-and-duplicates.md) | `noindex` vs `Disallow` vs 410, canonical conflicts, duplicate types, faceted navigation, soft 404s, Search Console index states |
| 14 | [Quality, E-E-A-T & spam](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/14-quality-eeat-and-spam.md) | The 16 spam policies, scaled content abuse, the line on AI-assisted content, directory thresholds, manual action recovery |
| 15 | [Measurement & verification](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/15-measurement-and-verification.md) | Search Console reports, BigQuery, the KPI set, proving a change, traffic-drop diagnosis |
| 16 | [Migrations & incidents](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/16-migrations-and-incidents.md) | URL inventory, redirect maps, rollback criteria, hack response |
| 17 | [Off-page & entity authority](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/17-offpage-and-entity-authority.md) | Link quality, digital PR, disavow, brand and entity building |
| 18 | [Beyond Google](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/18-other-search-engines.md) | Bing (and DuckDuckGo, Yahoo, Copilot), Yandex, Apple/Safari, Brave, Naver, Seznam, Baidu, IndexNow |

### How to read a rule

Each doc uses the same convention:

| Mark | Meaning |
|---|---|
| **✅ Do** | The engine's explicit recommendation |
| **⚠️ Gotcha** | A common mistake or a non-obvious interaction |
| **❌ Don't** | An anti-pattern the engine warns against |
| **Source:** | The official page the rule comes from |

### What the knowledge base says has changed

Advice that repeats the old version of these is out of date:

- INP replaced FID as a Core Web Vital in March 2024.
- FAQ rich results are gone for every site (7 May 2026), and so are `HowTo` rich results and the sitelinks search box.
- `rel=next/prev` has been unused by Google since 2019.
- Google does not support IndexNow; Bing and Yandex do.
- Bing still obeys `Crawl-delay`.
- `llms.txt` is not a ranking or citation lever; Google says Search ignores it, so keeping one for other services neither harms nor helps.
- AI Overviews and AI Mode have an opt-out: the Search Console **Search generative AI** setting (include is the default). `Google-Extended` does not control them: it covers training and grounding for Gemini apps outside Search. Google's Generative AI performance report shows impressions and, since 1 Dec 2026, clicks and CTR too.
- Bing is replacing `noarchive`/`nocache` as its AI controls with `ai-training:disallow` and `ai-grounding:disallow` (read from 1 Feb 2027); after 1 Mar 2027 the old values no longer count as AI preferences (`docs/18`).
- A robots.txt that answers 5xx or 429 with no cached copy **stops** Google crawling the site; network errors get no cached fallback at all (Google corrected its table on 2 Dec 2026, `docs/12`).
- Google does not read a sitemap index inside another sitemap index, and a `<lastmod>` with a time needs a time zone (`docs/06`).
- Ratings aggregated from other websites may never be marked up, even with attribution.
- The helpful content system has been part of Google's core ranking systems since March 2024; it is no longer a separate system. "Hit by HCU" now means "hit by a core update".
- Since 30 August 2026, manual actions under the **site reputation policy** ("site reputation abuse") no longer affect results for searches in the **European Economic Area**. They still apply everywhere else and still appear in Search Console, so a site with EEA and non-EEA audiences must still treat the policy as in force (`docs/14`).

### New sites: grow the sitemap, don't dump it

A new domain — or a large new section on an established one — should not publish its whole inventory at once. `docs/06` gives Google's documented reasons (a sitemap doesn't guarantee crawling; crawl demand follows perceived inventory and popularity; *Discovered – currently not indexed* means a postponed crawl; mass thin pages are scaled content abuse) and a ramp-up that is marked as practice: a seed sitemap of the best few hundred URLs, about 1–2 weeks to be absorbed, then small batches (for example 5–10 URLs every 1–3 days) that pass the index threshold, paused while the not-indexed counts grow. URLs waiting their turn stay unpublished or `noindex`, because leaving them out of the sitemap does not hide them. The agent workflow checks site maturity in Phase 0 and applies this in Phase 4.

### Google's ranking updates

`docs/09` lists every Google core, spam and Discover update from March 2024 to the **December 2026 updates**, with the rollout durations Google published. Use it to check whether a drop lines up with an update. The authoritative, always-current list is Google's [Search Status Dashboard](https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history): check dates there rather than from memory.

| Update | Started | Rollout |
|---|---|---|
| March 2024 core + March 2024 spam | 5 Mar 2024 | 45 days / ~15 days |
| June 2024 spam | 20 Jun 2024 | ~7 days |
| August 2024 core | 15 Aug 2024 | ~19 days |
| November 2024 core | 11 Nov 2024 | ~23.5 days |
| December 2024 core | 12 Dec 2024 | ~6 days |
| December 2024 spam | 19 Dec 2024 | ~7 days |
| March 2025 core | 13 Mar 2025 | ~14 days |
| June 2025 core | 30 Jun 2025 | ~17 days |
| August 2025 spam | 26 Aug 2025 | ~26.5 days |
| December 2025 core | 11 Dec 2025 | ~18 days |
| **February 2026 Discover core** | 5 Feb 2026 | ~21.7 days (Discover only) |
| March 2026 spam | 24 Mar 2026 | ~20 hours |
| March 2026 core | 27 Mar 2026 | ~12 days |
| May 2026 core | 21 May 2026 | ~12 days |
| June 2026 spam | 24 Jun 2026 | ~2 days |
| August 2026 spam | 18 Aug 2026 | ~2.5 days |
| September 2026 spam | 24 Sep 2026 | ~13.7 days |
| November 2026 core | 10 Nov 2026 | ~13 days 20 hours (complete 24 Nov 2026) |
| December 2026 spam | 8 Dec 2026 | ~1 day 4 hours |
| **December 2026 core** | Pre-announced 24 Nov 2026 for December | Not released as of 16 Dec 2026: check the dashboard |

Google now pre-announces significant ranking updates on the Search Status Dashboard; the December 2026 core update was the first core update announced ahead of its release.

What the knowledge base says about them:

- **Core updates are not penalties.** They are broad recalibrations run several times a year, and a drop is often relative: others improved.
- **Not every core update is announced.** Google also runs smaller core updates without announcing them, so improvements can register between named updates. Recovery often shows at the next core update (months), but it does not have to wait for it (`docs/09`, `docs/14`).
- **Spam updates do not name their targets.** Google announces them as normal spam updates and does not say which policies each one targets; press readings of what an update did or did not hit are interpretation, not Google statements (`docs/14`).
- **Measuring an update:** wait until the rollout is **complete**, then at least **one more full week**, and compare that week with **the week before the rollout began**, not with the rollout period. If the week after falls on a seasonal peak or trough (Black Friday, holidays, a sale), a week-over-week comparison measures the season, not the update: compare year-over-year for the same weeks, or against a control set of pages. Look at which pages and query types moved, not just the site total.
- **The November 2026 core update is the textbook case for the seasonal caveat.** It completed on 24 Nov 2026, so the first clean week contains Thanksgiving and Black Friday, and the December core update was due soon after. Compare year-over-year or against a control set (`docs/09`).
- **Discover has its own core updates.** The first started on 5 February 2026 (English-language users in the US first). Google's stated goals: more locally relevant content, less sensational content and clickbait, more in-depth, original and timely content from sites with expertise. Discover and Search move independently: a Discover drop with stable Search rankings is diagnosed in the Discover performance report, not the Search one. `verticals/12` (news and media publishers) covers what this means for headlines and lead images.

To diagnose a drop step by step, `docs/15` has the traffic-drop decision tree, and the **Diagnose a traffic drop** prompt in the [Prompt Library](Prompt-Library#07--monitoring--diagnosis) walks an assistant through it.

### The one-paragraph summary (from `docs/README.md`)

Give every important page a **unique title/description**, a **self-referential canonical** (plus **bidirectional hreflang** if multilingual), correct **`index,follow`** robots, **server-rendered** content, **crawlable `<a href>`** links (including real pagination), **type-appropriate JSON-LD** that reflects only visible content, **descriptive image alt + dimensions**, and list it in an **XML sitemap**. Keep internal search results and live tools **`noindex`**, keep dashboards **private**, and write for **people, not crawlers**.

---

## Industry verticals

[`verticals/`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/verticals/README.md) holds **24 industry overlays**: the schema.org types, structural pitfalls and GEO notes specific to one kind of site. They are **additive**: a vertical adds emphasis and checks on top of the core audit, it never replaces it. In Phase 0 the agent picks the matching ones (a site can match more than one).

| # | Vertical | # | Vertical |
|---|---|---|---|
| 01 | E-commerce / Online Retail | 13 | Blog / Content / Personal Brand |
| 02 | SaaS / B2B Software | 14 | Job Boards & Recruitment |
| 03 | Local Service Business | 15 | Marketplace / Two-Sided Platforms |
| 04 | Real Estate | 16 | Directory & Listing Sites |
| 05 | Healthcare / Medical (YMYL) | 17 | Mobile App Landing Pages |
| 06 | Legal Services (YMYL) | 18 | Video / Streaming Platforms |
| 07 | Finance / Fintech / Insurance (YMYL) | 19 | Podcast Sites |
| 08 | Education / Online Courses | 20 | Nonprofit / NGO |
| 09 | Travel & Hospitality | 21 | Discord Utility / Moderation Bots |
| 10 | Restaurant & Food Delivery | 22 | Discord Music / Media Bots |
| 11 | Automotive | 23 | Minecraft Server Lists / Game Server Directories |
| 12 | News & Media Publishers | 24 | Digital Product / Code Marketplace |

If no vertical matches, that is fine: the core `docs/01`–`18` workflow is complete on its own.

---

## Checklists, templates and examples

| Folder | File | Use |
|---|---|---|
| `checklists/` | `infrastructure-checklist.md` | Shared systems that affect many pages: central metadata helper, HTTPS and host consolidation, robots.txt, other engines, XML sitemap, i18n/hreflang, shared components, rendering defaults. Fix these first. |
| `checklists/` | `public-page-checklist.md` | Run against every `public-index` page: metadata, i18n, structured data, structure and links, rendering and performance, images, sitemap |
| `templates/` | `routes-inventory.md` | Shape of `ROUTES-INVENTORY.md` (Phase 1) |
| `templates/` | `audit-progress.md` | Shape of `SEO-AUDIT-PROGRESS.md`: stack report, scores, backlog, per-page findings, verification log, final summary |
| `templates/` | `live-signals.md` | Shape of the Phase 5 section |
| `examples/` | `nextjs-blog-example.md` | A trimmed worked example of Phases 0–4 on a small Next.js (App Router) blog |
| `prompts/` | `00`–`05` | The phase instructions themselves (see [Agent Workflow](Agent-Workflow)) |

Every checklist item cites the doc it comes from.

---

## Usage guides in the repository

- [`GUIDE.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/GUIDE.md): the full usage guide in English
- [`CHANGELOG.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/CHANGELOG.md): what changed in each version, and under `Unreleased`, what has changed since the last release

Spotted a rule that has changed? See [Contributing](Contributing): every update needs a source link.
