![SEO Prompt Master: audit a live site for Google, Bing, Apple and the AI crawlers](images/banner.png)

# SEO Prompt Master

**Google SEO, every other search engine and AI answer engines, packaged as an agent skill, a prompt library and an audit tool that runs against your live server.**

SEO Prompt Master helps developers and SEO people answer two questions with evidence instead of guesswork:

1. *What does my site actually return to search engines and AI crawlers right now?*
2. *What exactly should change in the code, and in what order?*

It does that with five parts that live in one repository:

| Part | What it is | Where |
|---|---|---|
| **Audit tool** | `seo-audit.mjs`: fetches your robots.txt, sitemap and pages, then computes an **SEO Score** and a **GEO Score** out of 100 with every finding cited | [Audit Tool](Audit-Tool) |
| **Deploy tripwire** | `seo-smoke.sh`: a ten-second check you run after every deploy | [Smoke Test](Smoke-Test) |
| **Agent skill** | `install.sh` writes the entry file that each coding agent reads, so "run the SEO audit" starts a full audit-and-fix workflow | [Agent Workflow](Agent-Workflow) |
| **Prompt library** | 47 copy-paste prompts in 8 categories, also shipped as a CSV | [Prompt Library](Prompt-Library) |
| **Knowledge base** | `docs/01` to `docs/18`: cited rules from Google Search Central, web.dev and the other engines' own documentation | [Knowledge Base](Knowledge-Base) |

No account, no API key and no dependencies. The audit tool only needs **Node.js 18 or newer**. (An optional `CRUX_API_KEY` of your own makes the real-user Core Web Vitals lookup reliable.)

---

## Why it is worth your time

- **It runs, it does not only advise.** Reading code tells you what a project *intends*; only a request tells you what the server *returns*. The audit tool finds problems that source review cannot: soft 404s per template, one-way hreflang sets, canonicals that point at redirects or `noindex` pages, a `noindex` sent in the `X-Robots-Tag` header, metadata that a framework streams after `</head>`, broken and redirecting internal links, and redirect chains.
- **It asks the server as each crawler.** robots.txt says what a crawler *may* fetch; the live probe requests the homepage as Googlebot, Bingbot, GPTBot, ClaudeBot, PerplexityBot and 11 more, and shows what each one is actually *served*: a CDN's AI-bot block, a WAF refusal, a `noindex` or a thinner page served only to crawlers.
- **Not Google-only.** robots.txt is resolved per RFC 9309 for **30 crawlers**: Googlebot, Bingbot, YandexBot, Applebot, DuckDuckBot, Baiduspider, Yeti (Naver), SeznamBot and 22 AI crawlers split into training, AI search and user-triggered. Blocking Bingbot by accident is a P1, because Bing also feeds DuckDuckGo, Yahoo and Copilot.
- **Scores with their working shown.** Every finding has a severity (P1, P2, P3), a category and a `docs/` rule. The report shows *where the points went*, not just a number.
- **Real-user Core Web Vitals, without setup.** LCP, INP and CLS at the 75th percentile come from CrUX, reported beside the score rather than inside it.
- **Honest about its limits.** It does not measure content quality or backlinks, it cannot see what crawlers receive from their own verified IPs, and it says so in every report. When a site refuses the tool, it reports that rather than disguising itself. A high score means the technical foundation is sound, not that a site will rank.
- **Current and cited.** The knowledge base was re-checked claim by claim against the engines' own documentation in December 2026, its Google ranking-update timeline runs through the December 2026 spam update and the pre-announced December 2026 core update, and it is explicit about what changed: INP replaced FID, FAQ rich results are gone (May 2026), `HowTo` rich results are gone, `rel=next/prev` is unused by Google, and `llms.txt` is not a ranking or citation lever.
- **Tested.** Both tools run against a healthy and a deliberately broken fixture site on every push to `main` and every pull request, on Node 18, 20 and 22.

---

## Three ways to use it

![Three ways to use SEO Prompt Master: audit a live site, let an agent audit and fix, or use a single prompt](images/three-paths.png)

| You have | Use | You get |
|---|---|---|
| A URL, nothing else | **Path A**: the audit tool | A scored report in about a minute |
| The project's code and a coding agent | **Path B**: the agent skill | Audit, a prioritized backlog, fixes in the code and a re-verified score |
| One specific question ("is my robots.txt right?", "why did traffic drop?") | **Path C**: the prompt library | A copy-paste prompt for that job |

The paths combine well. A typical first week: run Path A to see where you stand, run Path B to fix things, and use Path C prompts for the content and AI-visibility work the tool cannot measure.

---

## Quick start

### Path A: score a live site (1 minute)

1. Check that Node.js is 18 or newer:
   ```bash
   node --version
   ```
2. Run the auditor straight from GitHub (nothing is installed in your project):
   ```bash
   npx github:umutxyp/Seo-Promt-Master --url https://your-site.com --md seo-report.md
   ```
3. Open `seo-report.md`. Fix every **P1** first. See [Reading the Report](Reading-the-Report).

### Path B: let your coding agent audit and fix

1. Clone the repository once:
   ```bash
   git clone https://github.com/umutxyp/Seo-Promt-Master.git ~/seo-prompt-master
   ```
2. Install it into your project:
   ```bash
   cd /path/to/your-project
   bash ~/seo-prompt-master/install.sh
   ```
3. Open the project in your agent and say: **"Run the SEO audit. The live site is https://your-site.com"** (or ask it to start the dev server and use localhost).

### Path C: one prompt for one job

1. Open the [prompt library](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/README.md) and pick a category.
2. Copy the `text` block, replace every `{{variable}}`, and paste it into any assistant.

> **Note:** The audit tool works against a local build too: `--url http://localhost:3000`. Run it before you ship, not only after.

---

## Wiki pages

| Page | Read it when you want to… |
|---|---|
| [Installation](Installation) | Install or run it on macOS, Linux or Windows, update it, or remove it |
| [Configuration](Configuration) | See every flag, environment variable, script and built-in threshold |
| [Audit Tool](Audit-Tool) | Know exactly what `seo-audit.mjs` checks and how it samples a site |
| [Reading the Report](Reading-the-Report) | Understand the SEO Score, the GEO Score, severities and the crawler table |
| [Smoke Test](Smoke-Test) | Add the ten-second deploy tripwire |
| [Agent Workflow](Agent-Workflow) | Use the skill with a coding agent, phase by phase |
| [Prompt Library](Prompt-Library) | Find the right prompt among the 47 |
| [Knowledge Base](Knowledge-Base) | Browse `docs/01`–`18`, the 24 industry verticals, checklists and templates |
| [Deployment](Deployment) | Gate deploys and CI jobs with the tools |
| [Troubleshooting](Troubleshooting) | Fix common errors and read the FAQ |
| [Contributing](Contributing) | Send a fix, a rule update, a prompt or a new check |

---

## Credits

SEO Prompt Master is created and maintained by **Umut Bayraktar** ([@umutxyp](https://github.com/umutxyp)), founder and CEO of **[Codeshare Technology](https://codeshare.me)**, a software studio built on one idea: *software that stays free for the people who need it.*

The methodology comes from running real products, and the tools were tested against production sites before release. Other Codeshare products include [Beatra](https://beatra.app), [Sylon](https://sylon.app), [MCStat](https://mcstat.org), [JustDiscord](https://justdiscord.org), [JustAnime](https://justanime.me) and [Dotrai](https://dotrai.com).

- Repository: [github.com/umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)
- Codeshare: [codeshare.me](https://codeshare.me)
- License: [MIT](https://github.com/umutxyp/Seo-Promt-Master/blob/main/LICENSE) © Umut Bayraktar

The knowledge base is compiled from public documentation by Google Search Central, web.dev, Microsoft Bing, Yandex, Apple, Brave, DuckDuckGo and the AI crawler operators. All trademarks belong to their owners, and the project is not affiliated with or endorsed by any of them.

If it saved you time, **star the repository**.
