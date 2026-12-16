# Contributing

Search guidance moves, and framework recipes always help. Pull requests that update a rule with a source link, add a framework recipe or a prompt, or add a check to `tools/` (with a fixture test) are very welcome.

The full rules are in [`CONTRIBUTING.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/CONTRIBUTING.md). By contributing you agree that your work is licensed under the repository's [MIT License](https://github.com/umutxyp/Seo-Promt-Master/blob/main/LICENSE).

---

## Ground rules

1. **Every SEO claim needs a source.** Add or update the `Source:` link. Prefer `developers.google.com/search`, `web.dev`, or the engine's own docs (Bing, Yandex, Apple…). No source, no merge.
2. **Keep the `✅ Do / ⚠️ Gotcha / ❌ Don't` convention** in `docs/`.
3. **Separate ranking factors from accessibility and UX niceties.** Don't oversell something Google says is not a ranking signal.
4. **Prompts stay tool-agnostic.** They should work in any assistant or coding agent.

## What makes a good pull request

| Type | Where | What to do |
|---|---|---|
| **Doc update** | `docs/NN-*.md` | A rule changed: update the text and the source, and the dates in `docs/09` if relevant |
| **Framework recipe** | `prompts/04-apply-and-verify.md` or a new file in `examples/` | Concrete "how to fix X in Next.js / Nuxt / SvelteKit / Astro / Rails / Django / Laravel" notes |
| **Worked example** | `examples/` | A real `ROUTES-INVENTORY.md` / `SEO-AUDIT-PROGRESS.md` for a real stack |
| **Translation** | `docs-<lang>/` (for example `docs-tr/`, `docs-es/`) | Mirror the same `01`–`18` numbering and file names as `docs/`, so cross-references stay valid |
| **New topic doc** | `docs/<next-number>-<topic>.md` | Use the next free number and a kebab-case name, and link it from `docs/README.md`. Don't fold unrelated topics into an existing file |
| **New prompt** | The matching `prompt-library/NN-*.md` file | Same shape: a `###` title, a `**Use when:**` line and a `text` block. Then run `npm run prompts:csv` |
| **New check in `tools/`** | `tools/seo-audit.mjs` + `tests/fixtures.mjs` | Every check cites a `docs/` rule and comes with a fixture proving it **fires on the broken site and stays quiet on the healthy one** |
| **New vertical** | `verticals/<next-number>-<name>.md` | Next free number, kebab-case, add it to `verticals/README.md`. Only what is specific to that niche; cite `docs/` for anything universal |

## How

1. Fork the repository, create a branch and make your change.
2. Keep the change focused and cited.
3. Run the tests:
   ```bash
   npm test
   ```
4. If you touched prompts, regenerate the CSV:
   ```bash
   npm run prompts:csv
   ```
5. Open a pull request that describes what changed and links the official source. Every change is reviewed by the maintainer (`.github/CODEOWNERS` assigns `@umutxyp`).

---

## Code style and project conventions

| Area | Convention |
|---|---|
| Runtime | Node.js 18+, ES modules (`"type": "module"`, `.mjs` files) |
| Dependencies | **None.** The tools use only Node built-ins (`fetch`, `node:fs`, `node:zlib`, `node:test`) and, for the smoke test, Bash, curl and awk. Keep it that way. |
| Findings | Each finding in `seo-audit.mjs` is added with a severity (`P1`/`P2`/`P3`), a `docs/NN` rule, a location, a message, evidence and a category. If a check cannot be traced to a rule in `docs/`, it does not belong in the tool. |
| False positives | A check that cries wolf on a clean site is treated as broken. The healthy fixture must stay free of P1 and P2 findings. |
| `seo-smoke.sh` | No `set -o pipefail` (on purpose; see [Smoke Test](Smoke-Test#two-deliberate-choices)). Must pass `bash -n`. |
| Versioning | Semver. A **major** version means the workflow, file layout or scoring changed so that old output is no longer comparable. |

### What the test suite checks

`npm test` runs `node --test tests/*.test.mjs`:

| Test file | Checks |
|---|---|
| `tests/tools.test.mjs` | The audit tool passes the healthy fixture clean (no P1/P2, exit `0`, SEO ≥ 95, GEO ≥ 90) and catches every defect on the broken fixture (exit `1`); `--fail-on never` exits `0`; markup is read the way a browser reads it (end tags such as `</script >`, comments, custom elements such as `<title-bar>`, an unclosed script, character references escaped twice); a self-signed certificate is refused by default, accepted with `NODE_EXTRA_CA_CERTS` while `tlsVerified` stays `true`, and accepted with `--insecure` with `tlsVerified: false`; sitemaps are read the way Google reads them (nested indexes, HTML sitemaps, curly quotes, `lastmod` without a time zone, duplicates); Bing's `ai-training`/`ai-grounding` values are read as directives; the live probe catches a refused or dropped crawler, a `402`, a crawler-only `noindex` and a thinner page served to a crawler; broken and redirecting internal links, canonical edge cases, the robots.txt lint and the Core Web Vitals lookup (against a stub endpoint, kept out of the score); a server that refuses the tool is reported and never evaded; edge cases (no robots.txt, a locale-redirecting homepage, an unparseable canonical, an HTML robots.txt, a server answering 500) are reported, not crashed on or misfiled; mixed content is found over HTTPS; the smoke test reports the healthy site's checks as ok, fails the broken site (site-wide `Disallow`, soft 404), catches a `noindex` meta written content-first and a `noindex` served only to Googlebot |
| `tests/repo.test.mjs` | Every `docs/NN` citation points at an existing doc; every relative Markdown link resolves; every library prompt has a title, a **Use when:** line and a `text` block; the version matches across `VERSION`, `package.json`, the README badge and `CHANGELOG.md`; every workflow in `.github/workflows/` has a top-level `permissions:` block |

The fixture sites are served from memory by `tests/fixtures.mjs`, so the tests need no network. The TLS test serves a fixture over HTTPS with a throwaway self-signed certificate made by `openssl` on each run (no key is committed), and is skipped where `openssl` is not installed.

CI (`.github/workflows/test.yml`) runs on Node 18, 20 and 22, with a token limited to `contents: read`: `node --check tools/seo-audit.mjs`, `bash -n tools/seo-smoke.sh install.sh`, `npm test`, and `node tools/build-prompts-csv.mjs --check`.

### Releasing a new version

Update all four places together, or the `versions agree` test fails:

1. `VERSION`
2. `"version"` in `package.json`
3. The version badge in `README.md`
4. A new `## X.Y.Z — YYYY-MM-DD` entry in `CHANGELOG.md`

Until then, changes that are not in a release yet are listed under `## Unreleased` at the top of `CHANGELOG.md`. The `versions agree` test looks only for a line starting with `## X.Y.Z ` for the current version, so the `Unreleased` section does not affect it.

---

## Reporting a bug

Open an issue at [github.com/umutxyp/Seo-Promt-Master/issues](https://github.com/umutxyp/Seo-Promt-Master/issues) and include:

- the tool version (`node tools/seo-audit.mjs --version`) and Node version (`node --version`),
- the exact command you ran,
- what you expected and what happened,
- for a wrong finding: the finding text, the URL if it is public, and the relevant part of the HTML, header or robots.txt. The `--json` report is the most useful attachment.

A finding that is wrong on a real site is a bug worth reporting: several fixes in the changelog started exactly that way.

## Reporting a security issue

Do **not** open a public issue for a security problem. Report it privately through GitHub: **[Report a vulnerability](https://github.com/umutxyp/Seo-Promt-Master/security/advisories/new)** (the policy is in [`SECURITY.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/SECURITY.md)). Include what you found, how to reproduce it and what an attacker could do with it. The fix is published together with a security advisory that credits you, unless you prefer otherwise.

Security fixes are made on the latest version in the `main` branch, so update to it before reporting.

Keep in mind that `--insecure` deliberately turns off TLS certificate checks for a run; reports about that flag doing what it says are not vulnerabilities.
