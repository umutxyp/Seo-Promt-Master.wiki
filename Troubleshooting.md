# Troubleshooting

Real problems you may hit with the audit tool, the smoke test, the installer and the agent workflow, with their fixes. The [FAQ](#faq) is at the bottom.

- [Audit tool: errors and exit codes](#audit-tool-errors-and-exit-codes)
- [Audit tool: findings that surprise you](#audit-tool-findings-that-surprise-you)
- [Smoke test](#smoke-test)
- [Installer](#installer)
- [Agent workflow](#agent-workflow)
- [Repository tests](#repository-tests)
- [FAQ](#faq)

---

## Audit tool: errors and exit codes

### It printed the flag list and exited with code 1

`--url` is missing. The tool prints its help and exits `1` (in CI that looks like a failed job). Add `--url https://your-site.com`.

### `--max must be a positive number` (exit code 2)

The same message exists for `--concurrency` and `--timeout`. Each must be a number of 1 or more. A flag with no value after it also triggers this. `--links` is the exception: `--links must be 0 or a positive number`, because `0` turns the link check off.

### `--fail-on must be P1, P2 or never` (exit code 2)

Only those three values are accepted (any letter case).

### `Not a URL: …` (exit code 2)

The value of `--url` could not be parsed. Use a plain origin such as `https://example.com`. If you leave out the scheme, `https://` is assumed.

### Every URL shows "no response" and robots.txt is a P1

The tool could not make any request. Check, in this order:

1. **Node version:** `node --version` must be 18 or newer. The tool relies on Node's built-in `fetch`.
2. **Reachability:** can you open the URL from the same machine? Try `curl -I https://your-site.com/robots.txt`.
3. **Timeout:** slow servers may need more than the default 20 seconds: `--timeout 60000`.
4. **Certificate:** TLS certificates are verified by default, so a server with a self-signed certificate is refused. For your own staging server, run with `NODE_EXTRA_CA_CERTS=staging-cert.pem` (that server's certificate or its CA), which keeps the checks on. `--insecure` turns them off for the whole run; use it only against a server you control. See [Configuration › TLS certificates](Configuration#tls-certificates).

### `robots.txt returned 5xx` or `429` (P1)

A 5xx on robots.txt stops Googlebot crawling the whole site for a while, so this is treated as a blocker — and so is a **429**, which Google treats as a server error, not as a missing file. Rate limiting or a WAF answering 429 on `/robots.txt` is the usual cause. Fix the server response for `/robots.txt` first. Google uses a cached copy for a while if it has one; with none, it stops crawling. Any other 4xx is a P2: crawlers then act as if there were no rules, so every rule you think you have is ignored.

### "N URLs answered this tool with a bot-protection challenge"

Cloudflare, Akamai, Imperva or a similar service challenged the tool's request. From a datacenter IP that is normal, and those pages are **not scored**. What matters is whether real search crawlers get through:

1. In Search Console, check **Settings → Crawl stats** for a spike in 403/503 responses.
2. Run **URL Inspection** on one of the listed URLs.
3. Make sure verified bots are allowed in your WAF.

You can also run the tool from your own network, or, on your own site, pass `--user-agent "…"` with an identity your WAF allows. A challenge served to a *verified* search crawler would be a real P1.

### Many pages show 429, or "URLs still answered this tool 429"

The server limits how fast one client may ask. Since 2.5.0 the tool backs off on its own (honouring `Retry-After`) and reports pages that stay limited once, not as one P1 each. For a complete audit, slow it down: `--concurrency 1 --delay 2000` (raise the delay if 429s remain). On your own server you can also allow the auditing machine's IP in the rate limiter for the run. For search, check that verified Googlebot is not rate-limited: URLs that answer 429 for more than 1–2 days may be dropped from the index (`docs/12`).

### Can it audit my origin server directly, past the CDN?

There is no `--resolve` option on purpose: crawlers reach the site through the CDN, so an audit that skips it measures what no crawler sees, and pointing a tool at an origin behind a CDN is how CDN and WAF protection gets bypassed. For your own origin, audit its own hostname, or map the public hostname to the origin's IP in your machine's hosts file for the run.

### "The server refused this tool's user agent"

The homepage answered the tool's own user agent with 401, 403, 429, a challenge or a dropped connection, so the refused pages were not audited and the scores are not meaningful. The tool reports this instead of disguising itself. If it is your site, allow the tool in the WAF for the audit, or re-run with `--user-agent` set to an identity your own rules accept. If it is someone else's site, respect the refusal.

### The live probe shows ⛔ for Googlebot or Bingbot

The server refused a request that *claimed* to be that crawler, from your machine. Many WAFs refuse spoofed search-crawler user agents from unverified IPs, which is correct behaviour. Check what the real crawler gets: **URL Inspection → Test live URL** in Search Console, Bing Webmaster Tools' URL Inspection, and the crawl stats for 403/503 spikes. If those show refusals too, allow verified bots in the WAF. `--no-live-bots` skips the probe.

### "AI crawler refused although robots.txt allows it"

robots.txt says yes, but the server says no: typically a CDN's "block AI bots" switch or a WAF rule. Decide which one is your policy (`docs/10`) and make the other agree. A `402` means pay-per-crawl is on, which is a choice, not an error.

### Core Web Vitals: "PageSpeed Insights' shared keyless quota is spent"

Without a key the tool asks PageSpeed Insights, whose quota is shared by everyone calling it without a key. Create a free Google API key with the **Chrome UX Report API** enabled and run with `CRUX_API_KEY=… node tools/seo-audit.mjs …`. Keep the key in your environment or CI secrets, never in the repository. "Not enough Chrome users for CrUX data" means CrUX itself has no data for the site; use lab tools instead (`docs/05`).

### "Links to internal URLs that answer with an error"

Internal links whose target answers 404, 410 or 5xx (401, 403 and 429 are not counted, because they usually mean the tool was refused, not that the page is gone). Fix or remove the links. Only up to `--links` targets (default 50, most-linked first) are checked, so raise it for wider coverage.

### "No sitemap URLs found"

There is no `Sitemap:` line in robots.txt and `/sitemap.xml` is missing or empty, so **only the homepage** was audited. Add a sitemap and reference it from robots.txt with an absolute URL (`docs/06`), or work from the homepage findings first.

### The score says "provisional"

Only part of the sitemap was fetched. Raise `--max` (default `40`) for wider coverage. Large sites will often stay provisional; that is expected and honest.

### I passed a page URL but it audited the whole site

The tool uses only the origin of `--url`. `https://example.com/blog/post` audits `https://example.com`, starting from the homepage and the sitemap. To focus on one section, add it to `--404-paths` for soft-404 probing, or use the **Deep audit of a single page** prompt in the [Prompt Library](Prompt-Library#01--start-here).

### "TLS certificates are NOT verified in this run"

`--insecure` sets `NODE_TLS_REJECT_UNAUTHORIZED=0`, which turns certificate checks off for every host the run touches, so the tool prints this warning on standard error (even with `--quiet`), and Node may print its own warning about the variable. Both are expected. The report records it too: `"tlsVerified": false` in JSON and **TLS certificates were not verified** in the Markdown header. Do not use `--insecure` against production; prefer `NODE_EXTRA_CA_CERTS`, which keeps the checks on.

If the warning names `NODE_TLS_REJECT_UNAUTHORIZED=0` instead of `--insecure`, you did not pass the flag: the variable is already set in your shell or CI environment. Unset it to get a verified run.

---

## Audit tool: findings that surprise you

### "Canonical points elsewhere"

This is a P3 that asks you to confirm intent. A canonical to another URL is correct for a variant page (a filtered list, a print view) and a bug for a page that should rank on its own. If it is intentional, ignore it.

### "Missing page answers 200 — a soft 404"

The tool requested a URL that cannot exist (`…/seo-audit-nonexistent-<id>`) under one of your templates, and the server answered `200`. Google drops such URLs and, over time, discounts the template. In Next.js App Router, look for a `loading.tsx` or Suspense boundary above the segment: it flushes a `200` shell before `notFound()` runs. If the page also says `noindex`, the finding is a P3 instead of a P1.

### "`<title>` is emitted after `</head>`"

Your framework streams metadata. Browsers and Googlebot hoist it, but a bot that stops reading at `</head>` (as many AI crawlers do) sees an untitled page. The tool's own hint: in Next.js, widening `htmlLimitedBots` makes metadata blocking for every bot.

### "The raw HTML does not contain this page's own subject"

The page's heading (or its title, if it has no `<h1>`) is not in the HTML the server sends: the content arrives with JavaScript. Most AI crawlers never run JavaScript. Move the data fetch to the server (SSR/SSG/ISR). If the page *is* server-rendered and simply short, you get a different, milder P3 about word count instead.

Text inside a `<script>`, a `<style>` or an HTML comment never counts, however its end tag is written (`</script >` and `</script data-x="1">` close a script, as in a browser). If the subject is in the HTML but after a `<script>` or `<!--` that is never closed, the tool, like a browser, treats the rest of the document as script or comment. Close it.

### "robots.txt blocks N script/stylesheet file(s) this page needs"

A `Disallow` (for example `Disallow: /_next/`) covers JS or CSS that the page loads. Google then renders without them and may see an empty page. Allow those paths for Googlebot.

### "robots.txt blocks Bingbot from the homepage"

Often caused by a group that allows only `Googlebot` above `User-agent: *` with `Disallow: /`. Remember RFC 9309: a crawler obeys only its most specific group. Losing Bing also removes the site from DuckDuckGo and Yahoo results and from Copilot answers.

### "robots.txt takes no explicit position on AI crawlers"

Not a defect, a missing decision. Add explicit groups for the AI crawlers you want to allow or block, or a `Content-Signal:` line. The prompt **Decide the AI-crawler policy** helps. Until then the GEO Score is capped at 60.

### Images flagged for missing dimensions although they look fine

Images with `width` and `height`, or with a box reserved by CSS (`size-full`, `w-full`, `h-full`, `inset-0`, `aspect-*`, `object-cover`/`object-contain`, or inline `width`/`height`/`aspect-ratio` styles), are not flagged. If you reserve space another way (a class the tool does not recognise), the finding is a false positive you can ignore.

---

## Smoke test

### `/sitemap.xml → 404 (expected 200)`

The smoke test checks the exact path `/sitemap.xml`. If your sitemap lives elsewhere (for example a `.xml.gz` file listed in robots.txt), this line fails even though crawlers can find it. Serve `/sitemap.xml` too, or accept the line.

### `/ → 301 (expected 200)` or another 3xx

The smoke test does not follow redirects. Use your final, canonical host as the base URL (for example `https://www.example.com` if that is where you redirect to). If your homepage itself redirects (to a locale, for example), this line will keep failing.

### `homepage canonical missing` although the page has one

The check looks for the exact text `rel="canonical"` with double quotes. Single-quoted or unquoted attributes are not matched.

### `FAIL <root>/seo-smoke-nonexistent-… → 200 (expected 404)`

That template is a soft 404. See the soft-404 entry above. Make sure `SEO_SMOKE_404_PATHS` lists your real template roots; the default only probes `/`.

### `robots.txt blocks search crawlers site-wide with 'Disallow: /'`

A group for `*`, `googlebot`, `bingbot` or `msnbot` contains `Disallow: /`. Often a staging robots.txt that shipped. Blocking only AI crawlers such as `GPTBot` does **not** trigger this.

### `WARN Googlebot user agent → 403` (or Bingbot)

Only a warning: a WAF that refuses a spoofed crawler from your deploy machine is doing its job. Confirm with the engine's URL inspection tool that the real crawler gets `200`.

### `FAIL Googlebot user agent is served noindex`

Something serves `noindex` to that crawler and not to browsers: bot middleware, a dynamic-rendering branch, an edge rule. This is always a bug; find the code path that sniffs the user agent.

### It does not run on Windows

`seo-smoke.sh` needs Bash, `curl` and `awk`. Run it from Git Bash or WSL.

---

## Installer

### "You are already in the SEO Prompt Master repository."

You ran `install.sh` from inside the SEO Prompt Master folder. `cd` into the project you want to audit and run it from there:

```bash
cd /path/to/your-project
bash ~/seo-prompt-master/install.sh
```

### "– … already exists, skipped"

An entry file (`SKILL.md`, the Cursor rule or the Copilot instructions) already exists, and the installer never overwrites it. To get the new version, delete the file and run the installer again.

### "– AGENTS.md (…) already references SEO Prompt Master, left alone"

The same message can appear for `GEMINI.md`. The file already mentions SEO Prompt Master, usually because the section was appended on an earlier run. Re-running is safe and does not duplicate it.

### `bash: install.sh: No such file or directory`

Use the full path to the script inside your clone, for example `bash ~/seo-prompt-master/install.sh`.

---

## Agent workflow

### The agent does not start the workflow

Say it explicitly: "Read `.seo-prompt-master/START.md` and begin at Phase 0." If your agent does not read any entry file, paste `START.md` into the chat.

### The session ended in the middle of the audit

Open a new session and say **"resume the SEO audit"**. The agent reads `ROUTES-INVENTORY.md` and `SEO-AUDIT-PROGRESS.md`, says in one line where it stopped, and continues. The **Resume an interrupted audit** prompt does the same.

### The agent keeps asking whether to continue

The workflow tells it not to. Point it at the "Autonomy contract" section of `START.md`. If your environment asks for approval on every file edit or command, that is a setting of your agent, outside the workflow's control.

### The agent states a rule without a source

Ask for the `docs/` section behind it. The workflow requires a citation for every recommendation and "not covered by the knowledge base" when there is none.

---

## Repository tests

### `prompt-library/prompts.csv is out of date — run npm run prompts:csv.`

You edited a prompt in the Markdown files. Regenerate the CSV and commit it:

```bash
npm run prompts:csv
```

### `versions agree` fails

The version must match in four places: `VERSION`, `package.json`, the README version badge and a `## X.Y.Z ` heading in `CHANGELOG.md`.

### `every docs/NN citation points at an existing doc` or `relative Markdown links resolve` fails

A Markdown file (or `seo-audit.mjs`) cites a `docs/NN` number that does not exist, or links to a file path that does not exist. The test output lists each broken reference.

### `every workflow limits its token permissions explicitly` fails

A `.yml` or `.yaml` file in `.github/workflows/` has no top-level `permissions:` block. Add one that grants only what the job needs; the test workflow uses `contents: read`.

### `prompts.csv is out of date` fails in CI

`prompt-library/prompts.csv` is generated from the `prompt-library/NN-*.md` files. After editing a prompt, run `npm run prompts:csv` and commit the CSV with it.

### `TLS certificates are verified unless --insecure is given` is skipped

The test makes a throwaway self-signed certificate with `openssl` on each run and is skipped with "openssl not available" when `openssl` is not installed or cannot make that certificate. Install a current `openssl` to run the test; the other tests do not need it.

---

## FAQ

**Does it need an account or an API key?**
No. The tools have zero dependencies. They request the site you audit and the URLs it points to (its sitemaps, canonical targets, internal links, and the `http://` and `www` variants of the host), and ask Google's PageSpeed Insights for the site's public CrUX data (skipped for local addresses; `--no-field-data` turns it off). An optional `CRUX_API_KEY` of your own makes that lookup reliable. Running through `npx` also downloads the repository from GitHub.

**Does the audit tool change my site?**
No. It only sends requests and writes the report files you ask for (`--md`, `--json`). Code changes happen only in Path B, when your coding agent edits your project.

**Does it run JavaScript like a browser?**
No. It reads the raw HTML the server returns, which is what most AI crawlers see. That is exactly how it detects content that only appears after JavaScript runs.

**Can it check content quality or backlinks?**
No, and it says so in every report. Use the **Triage thin and low-value pages** and **E-E-A-T and trust audit** prompts, and `docs/14` and `docs/17`.

**Does a high score mean I will rank?**
No. Both scores measure technical readiness. Backlinks, content quality and competition are out of scope.

**My traffic dropped. Was it a Google update?**
Rule out a technical cause first: run the audit tool and the smoke test. Then check the date against the update timeline in `docs/09` and Google's Search Status Dashboard. If a core update is still rolling out, don't measure yet: wait until it has finished plus one full week, then compare with the week before it began. Check whether Search and Discover fell together or only one: Discover has had its own core updates since February 2026. The **Diagnose a traffic drop** prompt walks through it step by step. See [Knowledge Base › Google's ranking updates](Knowledge-Base#googles-ranking-updates).

**My new site has thousands of pages, but most sit in "Discovered – currently not indexed". Should I submit everything?**
No. Google documents that a sitemap doesn't guarantee crawling and that crawling time spent on URLs it shouldn't crawl holds the rest of the site back; that status means Google postponed the crawl. `docs/06` describes a ramp-up: a seed sitemap of the best few hundred pages, then small batches (for example 5–10 URLs every 1–3 days) that pass the index threshold, paused while the not-indexed counts grow. The schedule is practice, not a Google rule, and the agent asks before setting the caps. See [Knowledge Base › New sites](Knowledge-Base#new-sites-grow-the-sitemap-dont-dump-it).

**Should I add `llms.txt`?**
It is not an SEO or GEO lever (`docs/09`, `docs/10`). Having one does no harm either: the smoke test treats `/llms.txt` as optional, and the audit tool does not score it. The prompt **Should we add llms.txt?** walks through it.

**Does it work on localhost or offline?**
It works against `http://localhost:3000` or any local address. Host-consolidation checks are skipped for localhost, IP addresses and explicit ports.

**Does it verify TLS certificates?**
Yes, by default. For your own server with a self-signed certificate, use `NODE_EXTRA_CA_CERTS=<cert.pem>`, which keeps verification on. `--insecure` turns it off for the whole run, and the report then says **TLS certificates were not verified**. See [Configuration › TLS certificates](Configuration#tls-certificates).

**Which search engines does it cover?**
Google, Bing, Yandex, Apple, DuckDuckGo, Baidu, Naver and Seznam in the crawler matrix, plus 22 AI crawlers. `docs/18` covers how the engines differ.

**Which coding agents does the skill support?**
Any agent that reads one of the entry files the installer writes: project skills in `.claude/skills/`, `AGENTS.md` (OpenAI Codex CLI, Amp, Jules, Windsurf and others), Cursor rules, `GEMINI.md` and GitHub Copilot instructions.

**Can I get answers in my language?**
The prompts are in English. Add a line such as "Answer in Turkish." to the end of a prompt.

**Where are the rules?**
In [`docs/`](Knowledge-Base). Every rule cites its official source.

Still stuck? [Open an issue](https://github.com/umutxyp/Seo-Promt-Master/issues). See [Contributing](Contributing) for what to include.
