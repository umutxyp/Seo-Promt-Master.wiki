# Installation

SEO Prompt Master has no runtime dependencies and nothing to build. How you "install" it depends on what you want to do with it.

| Goal | Method | Needs |
|---|---|---|
| Score a site once | [Run with npx](#1-run-with-npx-no-install) | Node.js 18+ |
| Use the tools, run the tests, contribute | [Clone the repository](#2-clone-the-repository) | Git, Node.js 18+ |
| Let a coding agent audit and fix your project | [Install into a project](#3-install-into-a-project-for-coding-agents) | Git, Bash, Node.js 18+ |
| Ask one question in a chat assistant | [No install at all](#4-no-install-paste-a-prompt-or-startmd) | A browser |

---

## Requirements

| Tool | Version | Used by | Why |
|---|---|---|---|
| **Node.js** | **18 or newer** (`"engines": { "node": ">=18" }` in `package.json`) | `tools/seo-audit.mjs`, `tools/build-prompts-csv.mjs`, `npm test` | The auditor uses Node's built-in global `fetch`, which arrived in Node 18. CI tests on Node 18, 20 and 22. |
| **Bash** | any | `install.sh`, `tools/seo-smoke.sh` | Both are Bash scripts |
| **curl** and **awk** | any | `tools/seo-smoke.sh` | The smoke test fetches with `curl` and parses robots.txt with `awk` |
| **Git** | any | cloning | Only needed for methods 2 and 3 |

There is no `npm install` step for users: `package.json` has no dependencies.

Check what you have:

```bash
node --version    # must print v18.x or higher
bash --version
curl --version
```

> **Note:** If Node is older than 18, the auditor cannot work: depending on the version it either fails to start or cannot make any request, so every URL is reported as "no response". Upgrade Node first. See [Troubleshooting](Troubleshooting).

### Per operating system

| OS | Audit tool (`seo-audit.mjs`) | `install.sh` and `seo-smoke.sh` |
|---|---|---|
| **macOS** | Terminal | Terminal (Bash, curl and awk are available) |
| **Linux** | Any shell | Any shell with Bash, curl and awk |
| **Windows** | Runs natively in **PowerShell** (`npx …` or `node …\seo-audit.mjs`) | Run from **Git Bash** or **WSL** |

---

## 1. Run with npx (no install)

`package.json` declares the auditor as a command, so `npx` can download the repository and run it in one step. Nothing is added to your project; npm keeps the download in its own cache.

```bash
npx github:umutxyp/Seo-Promt-Master --url https://your-site.com --md seo-report.md
```

Check that it works:

```bash
npx github:umutxyp/Seo-Promt-Master --version
```

This prints the version (for example `2.4.0`; the [releases page](https://github.com/umutxyp/Seo-Promt-Master/releases) has the latest). Every flag is listed in [Configuration](Configuration).

> **Note:** `package.json` registers two command names for the same file, `seo-audit` and `seo-prompt-master`. Both run `tools/seo-audit.mjs`.

---

## 2. Clone the repository

```bash
git clone https://github.com/umutxyp/Seo-Promt-Master.git
cd Seo-Promt-Master
```

Now you can run everything directly:

```bash
# The thorough audit
node tools/seo-audit.mjs --url https://example.com --max 40 --md report.md

# The deploy tripwire
bash tools/seo-smoke.sh https://example.com

# The repository's own test suite
npm test
```

The same commands are available as npm scripts:

| Script | Runs |
|---|---|
| `npm run audit -- --url https://example.com` | `node tools/seo-audit.mjs` (arguments after `--` are passed through) |
| `npm run smoke -- https://example.com` | `bash tools/seo-smoke.sh` |
| `npm run prompts:csv` | `node tools/build-prompts-csv.mjs` (regenerates `prompt-library/prompts.csv`) |
| `npm test` | `node --test tests/*.test.mjs` |

---

## 3. Install into a project (for coding agents)

![What install.sh writes into your project](images/install-map.png)

`install.sh` copies the knowledge base, prompts and tools into your project and writes the entry-point file that each coding agent reads on its own.

### Step by step

1. **Clone SEO Prompt Master once**, somewhere outside your project:
   ```bash
   git clone https://github.com/umutxyp/Seo-Promt-Master.git ~/seo-prompt-master
   ```
2. **Go to the project you want to audit:**
   ```bash
   cd /path/to/your-project
   ```
3. **Run the installer from there:**
   ```bash
   bash ~/seo-prompt-master/install.sh
   ```
4. **Try the tool from the installed copy:**
   ```bash
   node .seo-prompt-master/tools/seo-audit.mjs --url https://your-site.example --max 25 --md seo-report.md
   ```
5. **Ask your agent:** "run the SEO audit". It finds the workflow on its own. See [Agent Workflow](Agent-Workflow).

> **Windows:** run step 3 from Git Bash or WSL. The audit tool in step 4 also runs in PowerShell.

### What it writes

| Path in your project | For | If the file already exists |
|---|---|---|
| `.seo-prompt-master/` | Everyone: `docs/`, `verticals/`, `prompts/`, `prompt-library/`, `checklists/`, `templates/`, `tools/`, `examples/`, plus `START.md`, `VERSION`, `GUIDE.md` and `GUIDE.tr.md` | Each copied folder is replaced with the new version |
| `.claude/skills/seo-audit/SKILL.md` | Agents that load project skills from `.claude/skills/` | Skipped, with a note |
| `AGENTS.md` | OpenAI Codex CLI, Amp, Jules, Windsurf and most other agents | A section is **appended** (separated by `---`). If the file already mentions "SEO Prompt Master", it is left alone |
| `.cursor/rules/seo-prompt-master.mdc` | Cursor | Skipped, with a note |
| `GEMINI.md` | Gemini CLI | Appended, same rule as `AGENTS.md` |
| `.github/copilot-instructions.md` | GitHub Copilot | Skipped, with a note |

The installer also rewrites paths inside the entry files (for example `tools/seo-audit.mjs` becomes `.seo-prompt-master/tools/seo-audit.mjs`), so the instructions point at files that exist in your project. Files inside `.seo-prompt-master/` itself, such as `START.md` and the phase prompts, are copied unchanged, so their paths are relative to that folder. It marks `seo-smoke.sh` and `seo-audit.mjs` as executable.

A successful run ends like this:

```text
Done. Try it now:

  node .seo-prompt-master/tools/seo-audit.mjs --url https://your-site.example --max 25 --md seo-report.md

Then ask your agent to 'run the SEO audit' — it will find the workflow on its own.
Single-task prompts: .seo-prompt-master/prompt-library/README.md · Guide: .seo-prompt-master/GUIDE.md
```

> **Note:** Do not run `install.sh` inside the SEO Prompt Master folder itself. It stops with: *"You are already in the SEO Prompt Master repository. Run this from the project you want to audit instead."*

### Should you commit the installed files?

That is your choice. Committing `.seo-prompt-master/` keeps one fixed version of the tools in your repository, which is handy for CI (see [Deployment](Deployment)). The README notes that a new **major** version means old scores are no longer comparable, so a fixed copy keeps your numbers consistent between runs.

---

## 4. No install: paste a prompt or START.md

- **Single task:** open the [prompt library](https://github.com/umutxyp/Seo-Promt-Master/blob/main/prompt-library/README.md), copy a prompt, fill in the `{{variables}}` and paste it into any assistant.
- **Whole workflow without installing:** put the repository next to your project (most agents auto-discover `AGENTS.md`), or paste [`START.md`](https://github.com/umutxyp/Seo-Promt-Master/blob/main/START.md) into a chat assistant and say "begin at Phase 0".

---

## Updating

**npx:** there is nothing to update in your project; npx resolves the repository on GitHub when it runs. To see which version ran, use `npx github:umutxyp/Seo-Promt-Master --version`.

**Clone:**

```bash
cd ~/seo-prompt-master && git pull
```

**Installed copy in a project:**

```bash
cd ~/seo-prompt-master && git pull
cd /path/to/your-project && bash ~/seo-prompt-master/install.sh
```

The `.seo-prompt-master/` payload is replaced. Agent entry files you already have are left untouched; to refresh them too, delete them (or, in `AGENTS.md` and `GEMINI.md`, remove the SEO Prompt Master section) and run the installer again. Read the [changelog](https://github.com/umutxyp/Seo-Promt-Master/blob/main/CHANGELOG.md) before upgrading across a major version.

## Removing it from a project

The installer only adds files, so removal is manual:

1. Delete `.seo-prompt-master/`.
2. Delete the entry files it created: `.claude/skills/seo-audit/SKILL.md`, `.cursor/rules/seo-prompt-master.mdc`, `.github/copilot-instructions.md` (only if the installer created them).
3. In `AGENTS.md` and `GEMINI.md`, remove the SEO Prompt Master section, or the whole file if the installer created it.
4. Delete any progress files your agent wrote: `ROUTES-INVENTORY.md`, `SEO-AUDIT-PROGRESS.md`.

---

Next: [Configuration](Configuration) · [Audit Tool](Audit-Tool) · [Agent Workflow](Agent-Workflow)
