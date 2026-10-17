# Deployment

SEO Prompt Master is not a service you host. There is no server, container or build to deploy. "Using it in production" means **wiring its two tools into your own release process**, so that SEO regressions stop a deploy instead of quietly costing traffic weeks later.

The most expensive SEO bugs are regressions nobody sees: a staging `noindex` that ships, a robots.txt that comes back empty, a template that starts answering `200` for missing pages. Both tools exist to catch exactly these.

| Tool | When | Speed | Needs |
|---|---|---|---|
| [`seo-smoke.sh`](Smoke-Test) | After **every** deploy, against production | About ten seconds | Bash, curl, awk |
| [`seo-audit.mjs`](Audit-Tool) | In CI against a local build, or on demand against production | Depends on `--max` | Node.js 18+ |

Both exit non-zero on failure, and both work against `http://localhost:3000`.

---

## 1. Pick where the tools live

| Option | How | Good for |
|---|---|---|
| **Installed copy** | `bash ~/seo-prompt-master/install.sh` in your project, then commit `.seo-prompt-master/` | Reproducible CI: the tool version only changes when you re-run the installer |
| **npx from GitHub** | `npx github:umutxyp/Seo-Promt-Master --url …` | One-off runs, no files in your repository |
| **A clone on the deploy host** | `git clone …` once, then `node /path/tools/seo-audit.mjs …` | Deploy servers you control |

The examples below use the installed copy (`.seo-prompt-master/tools/…`). With a clone, use `tools/…` from the clone instead.

> **Note:** The changelog follows semver, and a **major** version means old scores are no longer comparable. If you track scores over time, keep the tool version fixed and upgrade on purpose.

---

## 2. After every deploy: the smoke test

Run it after the new release is live, and roll back if it fails:

```bash
npm run build
swap_to_new_release
bash .seo-prompt-master/tools/seo-smoke.sh https://example.com || rollback
```

Probe your real templates for soft 404s:

```bash
SEO_SMOKE_404_PATHS="/ /blog /products" bash .seo-prompt-master/tools/seo-smoke.sh https://your-site.com || rollback
```

`swap_to_new_release` and `rollback` stand for your own deploy steps (a symlink switch, a service restart, a platform promote, and so on).

---

## 3. In CI: audit the build before it ships

Start the built site, wait for it, then run both tools against `localhost`. A GitHub Actions example (from the repository's guide):

```yaml
- run: npm ci && npm run build
- run: npm start & npx --yes wait-on http://localhost:3000
- run: bash .seo-prompt-master/tools/seo-smoke.sh http://localhost:3000
- run: node .seo-prompt-master/tools/seo-audit.mjs --url http://localhost:3000 --max 25 --md seo-report.md
- uses: actions/upload-artifact@v4
  if: always()
  with: { name: seo-report, path: seo-report.md }
```

- The audit step fails the job on any open **P1** (the default).
- The report is uploaded even when the job fails (`if: always()`), so you can read why.
- Host-consolidation probes are skipped automatically for `localhost`, IP addresses and explicit ports, so a dev server is never reported as a duplicate of itself.

### Choosing how strict CI should be

| `--fail-on` | The job fails when… | Use it when |
|---|---|---|
| `P1` *(default)* | Any crawl or index blocker is open | You are starting out; blockers only |
| `P2` | Any P1 or P2 is open | The site is clean and you want to keep it that way |
| `never` | Never because of findings (exit code `0`) | You only want the report, for example on a schedule or in a dashboard |

### Feeding a dashboard

`--json report.json` writes scores, the per-category breakdown, the crawler matrix and every finding as JSON. See [Reading the Report › The JSON report](Reading-the-Report#the-json-report) for the fields.

```bash
node .seo-prompt-master/tools/seo-audit.mjs --url https://example.com --max 80 --json seo-report.json --fail-on never --quiet
```

---

## 4. Against staging

```bash
node .seo-prompt-master/tools/seo-audit.mjs --url https://staging.example --md staging-report.md
```

TLS certificates are verified by default. If your staging server uses a self-signed certificate, trust that certificate (or its CA) for the run, which keeps the checks on:

```bash
NODE_EXTRA_CA_CERTS=staging-cert.pem node .seo-prompt-master/tools/seo-audit.mjs --url https://staging.example --md staging-report.md
```

`--insecure` is the explicit opt-in that turns certificate checks off for the whole run, for every host it touches. Use it only against a server you control, never as a default: the tool then warns on standard error and the report is marked **TLS certificates were not verified** (`"tlsVerified": false` in JSON). See [Configuration › TLS certificates](Configuration#tls-certificates).

If staging is meant to be `noindex`, expect P1 findings for that: the tool reports what crawlers would see. Run the gating audit against a production-like build instead (step 3).

---

## 5. Larger sites

- Raise `--max` for wider coverage. The tool samples **across** the sitemap with a stride, so more pages means more templates covered. The report labels the score *provisional* until every sitemap URL is covered.
- Lower `--concurrency` (default `4`) if your server or WAF rate-limits the tool, and raise `--timeout` (default `20000` ms) for slow pages.
- If a WAF challenges the tool, the challenged pages are reported once and not scored. See [Troubleshooting](Troubleshooting).

---

## 6. Ready-made prompt

The prompt **"Gate deploys with SEO checks (CI)"** in the [Prompt Library](Prompt-Library#07--monitoring--diagnosis) asks an assistant to wire these checks into your specific CI.

---

## How the repository tests itself

For reference, the project's own workflow (`.github/workflows/test.yml`) runs on every push to `main` and every pull request, on Node 18, 20 and 22:

```yaml
- run: node --check tools/seo-audit.mjs
- run: bash -n tools/seo-smoke.sh install.sh
- run: npm test
- name: prompt-library CSV is up to date
  run: node tools/build-prompts-csv.mjs --check
```

The job only checks out and tests, so its token needs nothing more than `contents: read`. A repository test fails if any workflow in `.github/workflows/` drops its top-level `permissions:` block.
