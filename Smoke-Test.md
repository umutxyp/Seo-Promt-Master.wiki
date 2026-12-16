# Smoke Test (seo-smoke.sh)

`tools/seo-smoke.sh` is the ten-second check you run **after every deploy**. The [audit tool](Audit-Tool) is the thorough pass you run on purpose; this one is the tripwire that catches the regressions nobody sees in a browser:

- a staging `noindex` that shipped to production,
- a robots.txt that came back empty or blocking,
- a WAF rule or bot middleware that serves Googlebot or Bingbot something a browser never sees,
- a canonical or JSON-LD block that stopped rendering,
- a template that started answering `200` for URLs that do not exist.

It needs only **Bash, curl and awk**. No Node.js.

---

## Usage

```bash
# From a clone
bash tools/seo-smoke.sh https://example.com

# Against a local build (also the default when you pass no URL)
bash tools/seo-smoke.sh http://localhost:3000

# Probe your own templates for soft 404s
SEO_SMOKE_404_PATHS="/ /blog /products /users" bash tools/seo-smoke.sh https://example.com

# Inside a project where install.sh was run
bash .seo-prompt-master/tools/seo-smoke.sh https://example.com
```

| Setting | Default | Meaning |
|---|---|---|
| First argument | `http://localhost:3000` | Base URL (a trailing `/` is removed) |
| `SEO_SMOKE_404_PATHS` | `/` | Space-separated template roots to probe for soft 404s |

It exits `0` when everything passes and `1` on any failure, so a deploy script can stop on it.

> **Note:** Set `SEO_SMOKE_404_PATHS` to your own template roots. The default only probes `/`, and a soft 404 is per template: a Suspense boundary or `loading.tsx` added above one segment turns that whole template's 404 into a `200` shell, with no visible symptom anywhere else.

---

## What it checks

| Group | Check | Fails when |
|---|---|---|
| **infrastructure** | `/robots.txt` | Status is not `200` |
| | `/sitemap.xml` | Status is not `200` |
| | `/` | Status is not `200` |
| **indexability** | Homepage robots meta | A `robots`, `googlebot` or `bingbot` meta tag contains `noindex` or `none` (either attribute order, single or double quotes) |
| | Homepage `X-Robots-Tag` header | The header contains `noindex` or `none` |
| | robots.txt site-wide block | `Disallow: /` appears in a group for `*`, `googlebot`, `bingbot` or `msnbot` |
| | robots.txt sitemap | No `Sitemap:` line |
| **crawler user agents** | Homepage requested as Googlebot, then as Bingbot | **Fails** when that user agent is served `noindex` (the `robots` meta or its own, and an `X-Robots-Tag` that is unscoped or scoped to it). Only **warns** (`WARN`) when the status is not `200` |
| **metadata** | Homepage canonical | No `rel="canonical"` in the HTML |
| | Homepage JSON-LD | No `application/ld+json` in the HTML |
| **404 handling** | Each root in `SEO_SMOKE_404_PATHS` | `<root>/seo-smoke-nonexistent-<pid>` does not return `404` |
| **optional** | `/feed.xml`, `/llms.txt` | Only if they return something other than `200` or `404` (a `404` prints `--   … not present`) |

Every request uses a 15-second timeout and the User-Agent `seo-smoke`, except the *crawler user agents* checks, which send Googlebot's and Bingbot's.

> **Note:** a refused crawler user agent is only a warning on purpose. A WAF that refuses a *spoofed* Googlebot coming from your deploy machine is doing its job; the real one comes from Google's verified IPs. Confirm with the engine's URL inspection tool (`docs/12`). A `noindex` served only to a crawler, on the other hand, is always a bug.

### Sample output

This is real output from the repository's broken test fixture, run with `SEO_SMOKE_404_PATHS="/ /a"`:

```text
seo-smoke → http://127.0.0.1:62839
infrastructure
  ok   /robots.txt → 200
  ok   /sitemap.xml → 200
  ok   / → 200
indexability
  ok   no noindex meta on homepage
  ok   no X-Robots-Tag noindex on homepage
  FAIL robots.txt blocks search crawlers site-wide with 'Disallow: /'
  ok   robots.txt advertises a sitemap
crawler user agents
  ok   Googlebot user agent → 200, indexable
  ok   Bingbot user agent → 200, indexable
metadata
  ok   homepage has a canonical
  FAIL homepage JSON-LD missing
404 handling
  ok   /seo-smoke-nonexistent-19231 → 404
  FAIL /a/seo-smoke-nonexistent-19231 → 200 (expected 404)
optional
  --   /feed.xml not present
  --   /llms.txt not present

seo-smoke: FAILURES — do not consider this deploy healthy
```

When everything passes, the last line is `seo-smoke: all checks passed`.

---

## Two deliberate choices

These look like bugs and are not:

- **No `set -o pipefail`.** `grep -q` exits on its first match, which closes the pipe and makes `curl` return 23. With `pipefail`, every successful match would count as a failure.
- **`Disallow: /` only fails for search-crawler groups.** Blocking `GPTBot` or `Google-Extended` outright is a deliberate AI policy (`docs/10`). Flagging it would teach people to ignore the script.

## Limits to know

- It does **not follow redirects**. Point it at the final host (for example the `https://www.` version if that is your canonical host). A homepage that itself redirects (to a locale, say) shows as `/ → 301 (expected 200)`.
- It checks **`/sitemap.xml`** exactly. A site that only serves its sitemap at another path (a `.xml.gz` file, for example) fails that line even if robots.txt lists the real one.
- The canonical check looks for the exact text `rel="canonical"` (double quotes).

If any of these do not fit your site, run the [audit tool](Audit-Tool) for the full picture, or adjust the script in your own copy.

---

## In a deploy script

```bash
npm run build
swap_to_new_release
bash tools/seo-smoke.sh https://example.com || rollback
```

`swap_to_new_release` and `rollback` stand for your own deploy steps. More examples, including CI, are on the [Deployment](Deployment) page.
