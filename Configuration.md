# Configuration

SEO Prompt Master has no config file. Everything is set with command-line flags, a few optional environment variables and a positional argument. This page lists all of them, with defaults taken from the code.

- [seo-audit.mjs flags](#seo-auditmjs-flags)
- [seo-smoke.sh settings](#seo-smokesh-settings)
- [install.sh](#installsh)
- [npm scripts](#npm-scripts)
- [build-prompts-csv.mjs](#build-prompts-csvmjs)
- [Agent entry files](#agent-entry-files)
- [Built-in thresholds](#built-in-thresholds-not-configurable)

---

## seo-audit.mjs flags

```bash
node tools/seo-audit.mjs --url <origin> [flags]
npx github:umutxyp/Seo-Promt-Master --url <origin> [flags]
```

| Flag | Default | What it does |
|---|---|---|
| `--url <origin>` | *(required)* | The site to audit. If you leave out the scheme, `https://` is assumed. Only the **origin** is used: `https://example.com/blog` audits `https://example.com`. |
| `--max <n>` | `40` | Maximum number of pages fetched, including the homepage. Must be a positive number. |
| `--concurrency <n>` | `4` | Requests in flight at once, across the whole run (page audit, host checks and live probe together). Must be a positive number. |
| `--delay <ms>` | `0` | Minimum gap between the start of one request and the next. `--concurrency 1 --delay 2000` audits a strict server one request every 2 seconds. See [Rate limits](#rate-limits). |
| `--timeout <ms>` | `20000` | Timeout for each request, in milliseconds. Must be a positive number. |
| `--json <file>` | *(none)* | Write the machine-readable report to this file. |
| `--md <file>` | *(none)* | Write the human-readable Markdown report to this file. |
| `--404-paths "<a b>"` | *(none)* | Extra template roots to probe for soft 404s, separated by spaces or commas, e.g. `"/blog /products"`. A missing leading `/` is added for you. |
| `--links <n>` | `50` | How many internal link targets (the most-linked first) are requested to find broken links and redirects. `0` turns the check off. |
| `--no-live-bots` | off | Skip the live crawler probe: requesting the homepage with 16 crawler user agents and a browser's. See [Audit Tool › The live crawler probe](Audit-Tool#the-live-crawler-probe). |
| `--no-field-data` | off | Skip the real-user Core Web Vitals lookup in CrUX. |
| `--fail-on <level>` | `P1` | When to exit with code `1`: `P1` (any P1 open), `P2` (any P1 or P2 open) or `never`. Case does not matter. |
| `--user-agent <ua>` | `Mozilla/5.0 (compatible; seo-audit/<version>; +https://github.com/umutxyp/Seo-Promt-Master)` | Override the User-Agent sent with every request. Meant for your own site, for example to match a WAF allow rule. The tool never changes its user agent by itself: when a server refuses it, the report says so instead. |
| `--insecure` | off | Skip TLS certificate checks for the whole run. Only for your own staging or local server with a self-signed certificate; prefer `NODE_EXTRA_CA_CERTS`, which keeps the checks on. See [TLS certificates](#tls-certificates). |
| `--quiet` | off | Print only the one-line summary. Progress lines and the full Markdown printout are suppressed. |
| `--version` | — | Print the version (read from the `VERSION` file, or `dev` if it is missing) and exit. |
| `--help` | — | Print the flag list and exit (code `0`, or `1` when `--url` is missing too). |

### What gets printed where

| Situation | Output |
|---|---|
| Always | A summary line on standard output: `<origin> — SEO Score N/100 · GEO Score N/100 · P1 n P2 n P3 n · N pages, N sitemap URLs, Ns` |
| Not `--quiet` | Progress lines (`seo-audit <version> → …`, `sitemap: N URLs`, `auditing N pages…`) on standard error |
| No `--json`, no `--md`, not `--quiet` | The full Markdown report is printed to standard output after the summary |
| `--json` and/or `--md` | The report is written to those files instead of being printed |
| Certificate checks off (`--insecure`, or `NODE_TLS_REJECT_UNAUTHORIZED=0` in the environment) | A warning on standard error, also with `--quiet`: `TLS certificates are NOT verified in this run (…) — use it only against a server you control.` |

### Exit codes

| Code | Meaning |
|---|---|
| `0` | No open finding at or above `--fail-on` (always `0` with `--fail-on never`) |
| `1` | At least one finding at or above `--fail-on` is open. Also returned when `--url` is missing (the help text is printed). |
| `2` | Invalid input: `--max`, `--concurrency` or `--timeout` is not a positive number, `--links` or `--delay` is not `0` or a positive number, `--fail-on` is not `P1`, `P2` or `never`, or `--url` is not a URL |

### Rate limits

A `429 Too Many Requests` is never taken as the page's answer:

1. The tool waits: the `Retry-After` header if the server sends one (capped at 60 s), otherwise 2 s, 4 s, then 8 s, and retries up to 3 times.
2. While the server keeps answering 429, the gap between **all** requests widens (1 s, 2 s, 4 s, up to 8 s, never below `--delay`). Ten answers in a row without a 429 halve it again.
3. After three URLs stay rate-limited, retries stop, so a run cannot drag on; later 429s are recorded as they come.
4. Pages that stay rate-limited are not scored. The report has one P2 listing them with the `--delay` to re-run with, instead of one P1 per page.

Live-probe requests (crawler user agents) get one retry and never widen the gap, so a WAF rule that rate-limits one bot by name cannot slow the whole audit.

### Environment variables you can set

All optional. The audit runs fully without any of them.

| Variable | Effect |
|---|---|
| `CRUX_API_KEY` | Your own Google API key with the Chrome UX Report API enabled. Real-user Core Web Vitals then come straight from the CrUX API, on your own quota. Without it, the tool asks PageSpeed Insights without a key, whose shared quota is often used up (the report then says so). |
| `PSI_API_KEY` | A PageSpeed Insights API key, used when `CRUX_API_KEY` is not set. |
| `NODE_EXTRA_CA_CERTS` | Extra trusted certificates for a staging server. See [TLS certificates](#tls-certificates). |

Keys are read from the environment only. They are never written to the reports, and the public repository contains none.

### Requests the tool sends

| Header | Value |
|---|---|
| `User-Agent` | `Mozilla/5.0 (compatible; seo-audit/<version>; +https://github.com/umutxyp/Seo-Promt-Master)`, or `--user-agent`. The live probe alone uses crawler and browser user agents, and only for the homepage. |
| `Accept` | `text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8`, the way Googlebot asks |

### Environment variable set by the tool

| Variable | Set when | Effect |
|---|---|---|
| `NODE_TLS_REJECT_UNAUTHORIZED=0` | Only when you pass `--insecure` | Node stops verifying TLS certificates for that whole run, on every host it touches (a sitemap or redirect on another host included). |

### TLS certificates

Certificates are verified by default, so a server with a self-signed certificate is refused and every URL on it shows "no response". To audit your own staging or local server behind one:

| Option | Certificate checks | How |
|---|---|---|
| `NODE_EXTRA_CA_CERTS` *(preferred)* | Stay on | `NODE_EXTRA_CA_CERTS=staging-cert.pem node tools/seo-audit.mjs --url https://staging.example`. The file is that server's certificate or its CA, in PEM format. |
| `--insecure` | Off for the whole run | `node tools/seo-audit.mjs --url https://staging.example --insecure`. Use it only against a server you control. |

Whenever checks are off, whether through `--insecure` or because `NODE_TLS_REJECT_UNAUTHORIZED=0` is already set in your environment, the tool says so: a warning on standard error, `"tlsVerified": false` in the JSON report, and **TLS certificates were not verified** at the end of the Markdown report's header line. An unverified run is never mistaken for a verified one.

---

## seo-smoke.sh settings

```bash
bash tools/seo-smoke.sh [base-url]
SEO_SMOKE_404_PATHS="/ /blog /products" bash tools/seo-smoke.sh https://example.com
```

| Setting | Kind | Default | What it does |
|---|---|---|---|
| First argument | Positional | `http://localhost:3000` | The base URL to check. A trailing `/` is removed. |
| `SEO_SMOKE_404_PATHS` | Environment variable | `/` | Space-separated template roots. For each one, the script requests `<root>/seo-smoke-nonexistent-<pid>` and expects `404`. |

Fixed values inside the script (edit the script to change them):

| Value | Setting |
|---|---|
| Request timeout | 15 seconds per `curl` call (`-m 15`) |
| User-Agent | `seo-smoke`, except in the *crawler user agents* section, which sends Googlebot's and Bingbot's |
| Optional files checked | `/feed.xml`, `/llms.txt` (fail only if they return something other than `200` or `404`) |

Exit code: `0` when all checks pass, `1` on any failure. See [Smoke Test](Smoke-Test) for the full list of checks.

---

## install.sh

`install.sh` takes **no options**. It installs into the current directory.

| Behaviour | Value |
|---|---|
| Target | The directory you run it from (`$(pwd)`) |
| Payload folder | `.seo-prompt-master/` |
| Folders copied | `docs`, `verticals`, `prompts`, `prompt-library`, `checklists`, `templates`, `tools`, `examples` |
| Files copied | `START.md`, `VERSION`, `GUIDE.md`, `GUIDE.tr.md` |
| Entry files | See [Installation › What it writes](Installation#what-it-writes) |
| Refuses to run | When the current directory *is* the SEO Prompt Master repository |

---

## npm scripts

Defined in `package.json` (run them from a clone):

| Script | Command |
|---|---|
| `npm run audit` | `node tools/seo-audit.mjs` |
| `npm run smoke` | `bash tools/seo-smoke.sh` |
| `npm run prompts:csv` | `node tools/build-prompts-csv.mjs` |
| `npm test` | `node --test tests/*.test.mjs` |

Pass arguments after `--`, for example `npm run audit -- --url https://example.com --max 20`.

`package.json` also declares two command names, `seo-audit` and `seo-prompt-master`, both pointing at `tools/seo-audit.mjs`.

---

## build-prompts-csv.mjs

| Flag | Default | What it does |
|---|---|---|
| *(none)* | — | Rebuilds `prompt-library/prompts.csv` from the Markdown files `prompt-library/NN-*.md` |
| `--check` | off | Does not write. Exits `1` with *"prompt-library/prompts.csv is out of date — run `npm run prompts:csv`."* if the CSV does not match the Markdown. CI runs this. |

The CSV columns are `act,prompt,category,source`.

---

## Agent entry files

These are the files `install.sh` writes. You can edit them in your project like any other file.

| File | Setting in the file | Meaning |
|---|---|---|
| `.claude/skills/seo-audit/SKILL.md` | Front matter `name: seo-audit` and a `description` | The description lists when the skill should load: SEO audits, indexing or crawl problems, canonicals, hreflang, sitemaps, structured data, traffic drops, migrations, AI-search visibility |
| `.cursor/rules/seo-prompt-master.mdc` | `alwaysApply: false`, empty `globs` | The rule is not forced into every request; it is picked up when the task matches its description |
| `AGENTS.md`, `GEMINI.md`, `.github/copilot-instructions.md` | Plain instructions | Point the agent at `START.md`, `docs/` and the audit tool |

### Files the workflow writes in your project

| File | Written in | Purpose |
|---|---|---|
| `ROUTES-INVENTORY.md` | Phase 1 | Every route, classified `public-index`, `public-noindex` or `private` |
| `SEO-AUDIT-PROGRESS.md` | Phases 2–5 (Phase 0 may put the stack report at the top) | Per-page findings, the backlog, scores and the verification log |
| `seo-report.md` (name is up to you) | Phase 0 | The audit tool's report |

The repository's `.gitignore` lists `seo-report.md` and `seo-report.json`, so reports created inside a clone are not committed by accident.

---

## Built-in thresholds (not configurable)

These values are fixed in `tools/seo-audit.mjs`. They are listed so you know what triggers each finding.

| Check | Threshold | Severity |
|---|---|---|
| robots.txt size | larger than 500 KiB | P2 |
| robots.txt status | 5xx, 429 or no response | P1 |
| robots.txt status | other non-200 (for example 404) | P2 |
| Sitemap files read | at most 25 per run (sitemap indexes are followed) | — |
| URLs in one sitemap file | more than 50,000 | P2 |
| Identical `lastmod` | more than 20 entries, all with the same date | P3 |
| Bingbot `Crawl-delay` | 10 seconds or more | P3 |
| Title length | more than 70 characters | P3 |
| Meta description length | more than 200 characters | P3 |
| Subject missing from raw HTML | fewer than 200 words **and** the page's own heading or title is not in the HTML | P2 |
| Thin server-rendered page | fewer than 120 words | P3 |
| Soft-404 probes | `/`, every `--404-paths` root and up to 6 first path segments seen in the crawl | P1 (P3 if the page says `noindex`) |
| Homepage redirects followed | up to 5 hops | — |

How these findings turn into scores is explained in [Reading the Report](Reading-the-Report).
