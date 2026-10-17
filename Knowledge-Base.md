# Knowledge Base

`docs/01`–`docs/18` is the **source of truth** for SEO Prompt Master. Every finding the audit tool reports and every recommendation the agent workflow makes points to one of these files. The rules are distilled from Google Search Central and web.dev, plus the official documentation of Bing, Yandex, Apple, Brave, DuckDuckGo and the AI crawler operators. The last full review was in **October 2026**.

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
| 09 | [2024–2026 Updates](https://github.com/umutxyp/Seo-Promt-Master/blob/main/docs/09-2024-2026-updates.md) | Helpful Content, core updates, AI Overviews, Starter Guide changes |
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
- FAQ rich results are limited to government and health sites; `HowTo` rich results are gone.
- `rel=next/prev` has been unused by Google since 2019.
- Google does not support IndexNow; Bing and Yandex do.
- Bing still obeys `Crawl-delay`.
- `llms.txt` is not a ranking or citation lever.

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
- [`GUIDE.tr.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/GUIDE.tr.md): the same guide in Turkish (see also [Türkçe Rehber](Turkce-Rehber))
- [`CHANGELOG.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/CHANGELOG.md): what changed in each version

Spotted a rule that has changed? See [Contributing](Contributing): every update needs a source link.
