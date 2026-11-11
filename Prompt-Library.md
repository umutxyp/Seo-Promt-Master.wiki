# Prompt Library

The prompt library holds **47 copy-paste prompts in 8 categories**, for the times you want one specific job done rather than the full audit. Each prompt follows the repository's rules: it ties advice to official guidance, asks for **evidence rather than assertions**, and refuses outdated advice (meta keywords, `llms.txt` as a fix, FID, `rel=next/prev`).

Source: [`prompt-library/`](https://github.com/umutxyp/Seo-Promt-Master/tree/main/prompt-library) in the repository.

---

## How to use a prompt

1. Open a category file below.
2. Copy the `text` block of the prompt you need.
3. Replace every `{{variable}}` (for example `{{url}}` or `{{framework}}`).
4. Paste it into any assistant: ChatGPT, Gemini, Copilot, Cursor or another.

The prompts work in plain chat. They work **much better** when the assistant can see this repository, or a project where `install.sh` was run: it can then cite `docs/`, run `tools/seo-audit.mjs` and edit the code.

> **Note:** The prompts are written in English. To get the answer in another language, add a line such as "Answer in Turkish." at the end.

### Example: the 15-minute health check

```text
Act as a senior technical SEO. Give me a fast health check of {{url}}.

If you can run commands, run: npx github:umutxyp/Seo-Promt-Master --url {{url}} --max 15 --md seo-report.md
and base the answer on that report. If you can't, fetch these yourself: /robots.txt, the sitemap it lists, the homepage HTML, and 2 inner pages.

Report exactly:
1. Top 5 problems, ranked by impact. Use P1 (crawl/index blocker), P2 (misrepresented) or P3 (hygiene), with the evidence for each: the URL plus the header, tag or line you saw.
2. Crawler access: is the site open to Googlebot, Bingbot and Applebot? What is its AI-crawler policy (training vs AI search vs user-triggered)?
3. One quick win that can be done today.
Don't recommend llms.txt, meta keywords, or anything you can't tie to official search-engine documentation.
```

---

## 01 — Start here

File: [`01-start-here.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/01-start-here.md)

| Prompt | Use when |
|---|---|
| Full audit and fix (coding agent) | A coding agent has the project open and you want the whole job done |
| Quick 15-minute health check (URL only) | You have a URL but no code access, or want a fast verdict first |
| Deep audit of a single page | One important page (homepage, top landing page, money page) has to be right |
| Resume an interrupted audit | A long run hit a context limit or a new session started |
| Explain my seo-audit report | You ran `seo-audit.mjs` and want a plan a non-specialist can follow |

## 02 — Technical SEO

File: [`02-technical-seo.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/02-technical-seo.md)

| Prompt | Use when |
|---|---|
| Review and rewrite robots.txt | Before a launch, after a migration, or whenever someone touched robots.txt |
| Generate or fix the XML sitemap | The sitemap is missing, stale, or lists URLs it shouldn't |
| Hunt soft 404s, template by template | Search Console reports "Soft 404", or after adding loading states or Suspense boundaries |
| Untangle a canonical / duplicate cluster | "Duplicate, Google chose different canonical", or several URLs show the same content |
| Build a migration redirect map | Changing domain, URL structure or platform |
| Build and verify hreflang | The site is multilingual, or international traffic lands on the wrong locale |
| Diagnose JavaScript rendering problems | Pages are "Crawled – currently not indexed", or AI answer engines never quote you |
| Diagnose Core Web Vitals | The Core Web Vitals report is red, or PageSpeed field data fails |
| Design a faceted-navigation policy | Filters and sorting create thousands of URLs |
| Crawl-budget analysis from server logs | More than about 10,000 URLs and important pages are crawled rarely |

## 03 — On-page & content

File: [`03-on-page-and-content.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/03-on-page-and-content.md)

| Prompt | Use when |
|---|---|
| Write titles and meta descriptions in bulk | Many pages have missing, duplicate or boilerplate titles and descriptions |
| Fix the heading outline and semantics | No H1, several H1s, or headings chosen for font size |
| Plan internal linking | Important pages are rarely crawled, or new pages take weeks to be discovered |
| Triage thin and low-value pages | Many "Crawled – currently not indexed" pages, or after a core-update drop |
| E-E-A-T and trust audit | Health, finance, legal or review sites, or any site after a quality-related drop |
| Write a content refresh brief | A page is declining, or sits at positions 8–20 with high impressions |
| Resolve keyword cannibalization | Several of your URLs rank for the same query and swap places |

## 04 — Structured data

File: [`04-structured-data.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/04-structured-data.md)

| Prompt | Use when |
|---|---|
| Generate JSON-LD for a page type | A page has no structured data, or the wrong type |
| Validate existing JSON-LD | Search Console's Enhancements report shows errors, or the markup is old |
| Build the Organization / Person entity | Improving entity authority for knowledge panels and AI answer engines |
| Check Product / merchant markup | E-commerce or marketplace product pages |

## 05 — GEO: AI answer engines

File: [`05-geo-ai-search.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/05-geo-ai-search.md)

| Prompt | Use when |
|---|---|
| Decide the AI-crawler policy | robots.txt has no position on AI crawlers, or the business never decided one |
| Rewrite a page to be quotable (answer-first) | A page ranks but is never cited in AI answers |
| Entity consistency audit | AI engines describe the brand wrongly, confuse it, or don't know it |
| Test AI citations (manual tracking) | You need a baseline before GEO work, or proof afterwards |
| Should we add llms.txt? | Someone asks for `llms.txt` or an "AI SEO file" |
| Did AI Overviews take our clicks? | Impressions are stable or rising while CTR and clicks fall |

## 06 — Beyond Google

File: [`06-multi-engine.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/06-multi-engine.md)

| Prompt | Use when |
|---|---|
| Multi-engine readiness check | You have only ever looked at Google |
| Set up Bing Webmaster Tools and IndexNow | Bing (and with it DuckDuckGo, Yahoo and Copilot) under-indexes the site |
| Set up Yandex | Yandex has a meaningful share of your audience |
| Apple, Safari and Brave readiness | You care about iPhone users, Siri and Spotlight suggestions, or privacy-focused audiences |
| Regional engines: Naver, Seznam, Baidu | Your market is one where one of these engines leads |

## 07 — Monitoring & diagnosis

File: [`07-monitoring-and-diagnosis.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/07-monitoring-and-diagnosis.md)

| Prompt | Use when |
|---|---|
| Diagnose a traffic drop | Organic traffic fell and nobody knows why |
| Analyze a Search Console export | You have a Performance export (CSV or BigQuery) and want opportunities |
| Gate deploys with SEO checks (CI) | You want regressions caught before production, not after |
| Monthly SEO / GEO report | Stakeholders want a regular status update |
| Respond to a hacked site | Spam pages appear in the index, or Search Console shows a security issue |

**Diagnose a traffic drop** works through six steps in order: is it real, technical, a manual action, algorithmic, a SERP change, or seasonal. For the algorithmic step it checks whether the date lines up with a core, spam or **Discover** update on Google's Search Status Dashboard (not from memory), refuses to conclude while an update is still rolling out (it waits until the rollout has finished plus one full week), and asks whether Search and Discover fell together or only one of them. The update timeline behind it is in `docs/09`; see [Knowledge Base › Google's ranking updates](Knowledge-Base#googles-ranking-updates).

## 08 — Framework recipes

File: [`08-framework-recipes.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/08-framework-recipes.md)

| Prompt | Use when |
|---|---|
| Next.js (App Router) | Next.js 13+ with the `app/` directory |
| Nuxt | Nuxt 3/4 |
| SvelteKit / Astro / Remix | One of these frameworks |
| WordPress | WordPress, with or without an SEO plugin |
| Laravel / Django / Rails (server-rendered) | A classic server-rendered app |

---

## Five prompts to start with

- **Quick 15-minute health check** when you only have a URL
- **Review and rewrite robots.txt** before any launch
- **Write titles and meta descriptions in bulk**
- **Decide the AI-crawler policy**
- **Diagnose a traffic drop**

---

## The CSV version

[`prompt-library/prompts.csv`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/prompts.csv) holds every prompt as `act,prompt,category,source` rows, the shape used by prompts.chat, so you can import the library into prompt managers.

The CSV is **generated** from the Markdown files. Edit the Markdown, then regenerate:

```bash
npm run prompts:csv
```

CI runs `node tools/build-prompts-csv.mjs --check` and fails if the CSV is out of date.

## Adding a prompt

Add it to the matching category file in this shape:

````markdown
### Short imperative title

**Use when:** one line naming the situation it's for.

```text
The prompt. Variables in {{double_braces}}. Ask for evidence and an output format.
```
````

Keep it tool-agnostic, tie every rule to `docs/`, and never ask an AI to assert something the knowledge base does not back. The test suite checks that every prompt has a title, a **Use when:** line and a `text` block. See [Contributing](Contributing).
