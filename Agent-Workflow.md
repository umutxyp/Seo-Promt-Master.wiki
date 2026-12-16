# Agent Workflow

With the skill installed, a coding agent can take a project from "I want better SEO" to fixed, verified pages on its own. You start it with one sentence; the agent follows `START.md` phase by phase, writes its progress to two files, and ends with a computed SEO Score and GEO Score.

---

## 1. Install it into your project

```bash
git clone https://github.com/umutxyp/Seo-Promt-Master.git ~/seo-prompt-master
cd /path/to/your-project
bash ~/seo-prompt-master/install.sh
```

Details, Windows notes and what the installer writes: [Installation](Installation#3-install-into-a-project-for-coding-agents).

### Which file each agent reads

| Agent | Entry file it discovers |
|---|---|
| Agents that load project skills from `.claude/skills/` | `.claude/skills/seo-audit/SKILL.md` |
| OpenAI Codex CLI, Amp, Jules, Windsurf (and most others) | `AGENTS.md` |
| Cursor | `.cursor/rules/seo-prompt-master.mdc` |
| Gemini CLI | `GEMINI.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |

Every entry file says the same thing in the format its agent expects: follow `START.md`, treat `docs/01`–`18` as the only source of truth, and run the audit tool rather than only reading the code.

**Prefer not to install?** Put the repository next to your project (most agents auto-discover `AGENTS.md`), or paste `START.md` into any chat assistant and say "begin at Phase 0".

---

## 2. Start it

Open the project in your agent and say:

> **Run the SEO audit.** The live site is https://your-site.com
> *(or: start the dev server and use localhost)*

The agent finds the workflow itself. If it does not, point it at the file: "Read `.seo-prompt-master/START.md` and begin at Phase 0."

For the same job as a copy-paste prompt, use **Full audit and fix (coding agent)** in the [Prompt Library](Prompt-Library#01--start-here).

---

## 3. The phases

![The START.md workflow: six phases from bootstrap to live signals](images/workflow.png)

| Phase | Prompt file | What happens | Output |
|---|---|---|---|
| **0 — Bootstrap & detect** | `prompts/00-bootstrap.md` | Detects the framework and version, the rendering model (SSR, SSG/ISR or CSR), the routing convention, the i18n setup and where SEO code lives. Reads `docs/`, checks `verticals/` for a matching industry overlay, finds the typecheck/lint/build commands, and **runs `seo-audit.mjs`** for a baseline. | Stack report |
| **1 — Discover routes** | `prompts/01-discover-routes.md` | Lists **every** route (including dynamic ones as patterns) and classifies each one. Flags mismatches between a route's current state and its correct bucket. | `ROUTES-INVENTORY.md` |
| **2 — Audit each page** | `prompts/02-audit-page.md` | Runs the 9-point check on every `public-index` route. | `SEO-AUDIT-PROGRESS.md` |
| **3 — Prioritize** | `prompts/03-prioritize-fixes.md` | Turns findings into one backlog, infrastructure first. Re-checks a random ~15% of passes, then computes the **baseline** SEO and GEO scores. | Backlog + baseline scores |
| **4 — Fix & verify** | `prompts/04-apply-and-verify.md` | Works the backlog top-down: change → typecheck → lint → build → re-fetch → tick. Recomputes the scores and shows the before/after delta. | Fixes with evidence, final scores |
| **5 — Live signals** *(optional)* | `prompts/05-live-signals.md` | With a live public URL **and** a connected MCP SEO data tool, samples the homepage plus up to 5 pages for field Core Web Vitals, a live page scrape and sitemap coverage. Skipped (and said so) otherwise. The Phase 0 `seo-audit.mjs` report already carries the site's CrUX p75 values when CrUX has data. | A live-signals section |

### Route buckets (Phase 1)

| Bucket | Meaning | robots | In sitemap? |
|---|---|---|---|
| `public-index` | Real content people search for | `index,follow` | Yes |
| `public-noindex` | Reachable but should not rank: internal search results, live tools, auth screens, thank-you pages, print views | `noindex,follow` | No |
| `private` | Dashboards, admin, account settings, API | Blocked in robots.txt and behind auth | No |

Getting this wrong makes every later phase wrong: a page being *reachable* is not the same as it *deserving to be indexed*.

### The 9-point check (Phase 2)

1. **Metadata:** unique title and description, Open Graph and Twitter card (`docs/01`)
2. **Canonical, hreflang, redirects, host** (`docs/01`, `docs/02`)
3. **Robots:** `index,follow` for real content, `noindex` only where intended, a deliberate AI-crawler policy (`docs/01`, `docs/10`, `docs/18`)
4. **Structured data:** `WebPage` + `BreadcrumbList` baseline, plus a type that fits the page, reflecting only visible content (`docs/08`)
5. **Headings and semantics:** exactly one `<h1>`, a logical outline, landmarks (`docs/04`)
6. **Images:** descriptive `alt`, explicit dimensions, an eager LCP image and lazy images below the fold (`docs/07`)
7. **Internal links:** real `<a href>` links, descriptive anchors, crawlable `?page=n` pagination, `rel="ugc"`/`"sponsored"` where needed (`docs/03`, `docs/04`)
8. **Rendering:** main content in the server-rendered HTML, real 404s (`docs/05`)
9. **Sitemap:** listed, with an accurate `lastmod` (`docs/06`)

### Priorities (Phase 3)

| Priority | Examples |
|---|---|
| **P1 — crawl/index blockers** | Content only rendered client-side, uncrawlable pagination, soft 404s, `noindex` or `Disallow` on a page that should rank, broken canonical or hreflang |
| **P2 — structured data, dedup, correctness** | Missing or invalid JSON-LD, duplicates without a canonical, sitemap gaps |
| **P3 — hygiene and CWV polish** | Missing image dimensions, heading-order skips, type refinements |

**Order:** infrastructure P1 → page P1 → infrastructure P2 → page P2 → P3. A change to the central metadata helper, sitemap builder, robots file or i18n layer can fix hundreds of pages at once. Anything deliberately not fixed is logged as a skip with a `docs/` reason.

---

## 4. The rules the agent follows

- **`docs/` is the only source of truth.** Every recommendation cites a section (for example `docs/13 §soft 404`). If a rule is not there, the agent says "not covered by the knowledge base" instead of recalling it.
- **Never break the build.** Typecheck, lint and build after every change; fix failures before moving on.
- **Evidence, not assertion.** A page is fixed only after it has been re-fetched and the change seen in the output.
- **Persist progress** to `ROUTES-INVENTORY.md` and `SEO-AUDIT-PROGRESS.md`.
- **Respect intent:** reachable is not the same as indexable.
- **Keep going.** The agent does not pause between phases or pages to ask "should I continue?". It stops only if it cannot access the repository or build it, or if a finding needs a real business decision (for example "should `/internal-tool` be public at all?"). It asks that one question and continues with everything else.

## 5. What "done" means

From `START.md`, all of these must be true, with evidence:

- `ROUTES-INVENTORY.md` lists every route with a correct classification.
- `SEO-AUDIT-PROGRESS.md` has an audited and resolved row for every `public-index` page.
- Every `public-index` page has a unique title and description, a self-referential canonical (plus hreflang if multilingual), correct `index,follow` robots, at least one fitting JSON-LD block, exactly one `<h1>`, crawlable internal links and server-rendered content.
- Every `public-noindex` page emits `noindex`; every `private` route is blocked in robots.txt and absent from the sitemap.
- The sitemap covers exactly the `public-index` set with accurate `lastmod`.
- Typecheck, lint and build pass, and changed routes were rendered and checked.
- Phase 5 was run or explicitly skipped with a reason.
- A final SEO Score and GEO Score are reported with the category breakdown, coverage status (final or provisional) and the off-page caveat.

The run ends with a summary table: page → what changed → verification evidence.

---

## Tips that save hours

- **Answer the business questions it asks** (for example "should `/tools/x` be indexed?" or the AI-crawler policy). It is told to ask only those.
- **Long project?** If the session ends, open a new one and say **"resume the SEO audit"**. The two progress files hold everything, and the agent says in one line where it stopped.
- **Trust, but verify.** Before calling a score final, the workflow re-checks a random ~15% (at least 3) of its own ticks against real output. You can ask for the evidence behind any line.
- **Pick a vertical.** If your site matches one of the 24 [industry overlays](Knowledge-Base#industry-verticals), the agent applies it in addition to the core audit.

## Phase 5 requirements

Phase 5 needs both a live, publicly reachable URL (not localhost or staging behind auth) and an MCP-connected SEO data tool in the agent session. The repository names [RankParse](https://rankparse.com/docs/mcp) as the reference implementation; any MCP server with equivalent tools works. Live data is often rate-limited or billed per call, which is why the phase samples only a handful of pages.

---

Next: [Prompt Library](Prompt-Library) · [Knowledge Base](Knowledge-Base) · [Reading the Report](Reading-the-Report)
