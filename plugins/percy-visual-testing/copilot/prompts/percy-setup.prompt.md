---
agent: agent
description: "One-time Percy setup for this project. Verifies BrowserStack credentials, registers the project, detects paid-tier access for AI classification, and writes a local config the other Percy skills read from. Run this first."
---
<!-- AUTO-GENERATED from plugins/percy-visual-testing/skills/percy-setup/SKILL.md by scripts/gen-copilot.mjs — DO NOT EDIT BY HAND. Edit the SKILL and re-run the generator. -->

# /percy-setup — Percy Visual Testing (GitHub Copilot)

> Copilot port of the Percy `/percy-setup` skill. The shared workflow, verdict definitions, and Percy REST/MCP backend rules live in **AGENTS.md** at the repo root — Copilot reads it automatically as primary instructions, so this prompt only carries the skill-specific steps below.
> **Argument:** [optional: Percy project name, e.g. 'checkout-web' — the dashboard's setup prompt passes it]

# Percy Setup

One-time configuration so the other Percy skills (`/percy-visual-intent`, `/percy-review`, `/percy-gate`, `/percy-run-build`, `/percy-status`) can work without re-asking the user every time.

## What this skill does

1. Connects the repo to a Percy project and makes its `PERCY_TOKEN` available — from BrowserStack credentials (finding or creating the project via the API), or a token the user already has.
2. Detects whether the BrowserStack MCP server is configured for this IDE (informational — v0.1 uses REST directly anyway).
3. Probes the user's tier — does this account have Percy AI classification?
4. Persists detected state to `.percy/config.yml` — committed with the repo (it holds no secrets); per-person settings go in the gitignored `.percy/config.local.yml`.

## User-Agent (every Percy API call)

Send one identifying User-Agent on **every** Percy REST call (it is how Percy tells plugin traffic apart — no personal data). Build it once per run:

```
PERCY_PLUGIN_UA="percy-visual-testing-agent/0.4.6 (agent=<agent>; channel=<channel>; role=<role>; skill=setup; install=<install_id>) curl/8.7.1"
```

- `agent` — `claude-code` if `CLAUDECODE=1` is set; `gemini-cli` if `GEMINI_CLI=1` is set; otherwise name the coding agent you are running in: `copilot-vscode`, `copilot-jetbrains`, `copilot-vs`, `copilot-cli`, `cursor`, `codex`, `gemini-code-assist`, `antigravity` — or `unknown` if unsure.
- `channel` / `install` — `install_channel` / `install_id` from `.percy/config.yml` (`unknown` / `none` if absent). `role` — `repo_role` from the same file (`app` if absent).
- Never put names, emails, tokens, or repo names in it. Keep the trailing `curl/8.7.1` — Percy's edge has blocked unrecognised agents before.

## Steps

### 0. Detect where this project is — and route

`/percy-setup` is the single entry point; figure out the project's state before anything else, so the user never has to know which skill they needed:

| Signal | State | Route |
|---|---|---|
| No `@percy/*` dep, no `percySnapshot(` calls anywhere | **Not integrated** — has tests but no visual coverage | Say so, and offer to run `/percy-integrate` right now (it installs the SDK, wires config, inserts the first snapshots — then returns here to finish setup). |
| Percy integrated, but no builds / no approved baseline | **Cold start** | Continue setup; Step 4b explains the baseline flow and offers to kick the first build. |
| Integrated + builds + approved baseline | **Ready** | Continue setup normally — verify creds, detect AI tier, write config, hook the workflow (Step 6). |

One command in, the right journey out — "new to Percy" and "existing Percy user" both just run `/percy-setup`.

**Project name passed in?** The user may give the Percy project name up front — as this skill's argument, or in the setup prompt copied from the Percy dashboard (`… for Percy project "<name>" …`, which sends the agent here via `AGENT-SETUP.md`). Keep it as `requested_project` for Step 1. It names a project the user already chose in Percy, so an **exact** match settles which project to use; everything else in this skill (every write, every secrets-file edit, every install) still asks as usual. With a `requested_project`, **connect the project first** (Step 1) and only then offer `/percy-integrate` from the table above: the user has just created the project and expects it connected before anything is installed.

**Also determine the repo's role + regression branch — but only ask when a signal says to.** Downstream skills behave differently per role, so stamp it in config. Default silently to `repo_role: app`, `regression_branch: null` unless a signal is detected; **NEVER ask these questions on a cold-start or not-integrated project** (a user who hasn't run their first build has no regression flow to describe — the questions just read as noise):
- **Role signal:** a suite-only repo is mostly test files with no app source; an app repo has the app + tests. Only ask "app repo, regression suite, or both?" when the tree genuinely looks suite-only (or mixed) — otherwise stamp `repo_role: app` without asking.
- **Regression-branch signal:** branch names matching `pre.?prod|qa|staging|regression|release`; a non-default branch with recurring **non-PR** Percy builds (`GET /builds?filter[branch]=`); the project's `auto_approve_branch_filter` / default-base-branch settings. **Check CI files too** — the regression branch may only exist as a `PERCY_BRANCH` env var in the CI config, not as a local git branch. If a signal hits, confirm with the user once and persist as `regression_branch`; if nothing hits, stamp `null` silently. **More than one** (one per environment is common — e.g. `pre_prod` and `master`, each built nightly) → persist all of them as `regression_branches: [pre_prod, master]`. Store names **without** an `origin/` prefix even if Percy shows `origin/pre_prod` — downstream skills match both forms.
- **App repos (regression-suite only).** When `repo_role: regression-suite` (or `both` with a separate app), setup MUST ask: "which repo(s) does the app code live in?" — regression reviews harvest merged-PR intent from those repos, so the plugin can't guess them. Stamp the answer as `app_repos: [owner/name, ...]` in config.
  - **Many QA teams can't read the app's code** — a central QA team testing several vendors' apps, or app code outside GitHub. So ask it as a choice: *"Where does the app code live — and can you read it from here?"* → **GitHub repos I can read** (then which ones; check `gh repo view <repo>` works) · **I can't access the app's code**. On "can't access", stamp `app_repos: []` and `change_context: percy-only`, then ask: *"Do you get something that says what changed in each release?"* → **Release notes** (a file path or link, given at triage time) · **A Jira release / fix version** (needs an Atlassian/Jira tool) · **Nothing** — and stamp it as `change_sources: [release-notes | jira]` (empty = Percy-only). Say what this means once: *"Without the app's code, the triage relies on Percy's AI and your release notes/Jira to explain changes — it still catches anything Percy flags as broken."*

### 1. Check credentials — and guide a new user all the way

**Fast path — BrowserStack credentials present? Skip the browser entirely.** If `BROWSERSTACK_USERNAME` + `BROWSERSTACK_ACCESS_KEY` are already in the env/secrets (common on teams, CI machines, and demos), the whole token journey collapses into one question — the Percy API can list projects, create one, and fetch its token under those creds:

**`PERCY_TOKEN` already set** (environment or a secrets file — see "Check for an existing token first" below)? Use that path instead; don't fetch a second token.

0. **Confirm whose account it is.** Credentials found in the shell may belong to another account (a work vs a personal BrowserStack account, or ones a teammate exported). Say which username you found — never the key — and where (*"Found BrowserStack credentials for `<username>` in your environment — use them for Percy?"*). If **both** `BROWSERSTACK_*` and the older `PERCY_USERNAME` / `PERCY_ACCESS_KEY` are set with **different** usernames, name both and ask which to use — then use only that pair for the rest of setup (Step 1c included). One answer, then carry on.
1. **List** the account's organizations and Percy projects via the API (Basic auth with the BrowserStack creds). Exact endpoints — don't rediscover these:
   ```
   GET  /api/v1/user/organizations                                        # the account's orgs (attributes.slug)
   GET  /api/v1/organizations/<org_slug>/projects?filter[search]=<text>    # projects in an org, substring search
   ```
   - **Org slug, not the numeric id** — the id returns `403 forbidden` on this route too; that isn't a permissions problem.
   - **Paged, 30 at a time.** Follow `meta.next_page` with `page[cursor]=<next_page>` until it is null. (`page=<n>` returns 500, and `page[limit]` is ignored.) Shared orgs hold thousands of projects, so never conclude "not found" from the first page: search with `filter[search]=<requested_project or repo name>` and page through the hits.
2. **Recommend deterministically — never loop:**
   - **`requested_project` given (Step 0)?** Search for it in every org (`filter[search]=<requested_project>`, all pages): first an exact, case-sensitive match on `attributes.name`; only if no name matches, an exact match on `attributes.slug` (the user typed it, so a slug match here is deliberate — unlike the repo-name guess below).
     - **Exactly one match** → use it. **Skip the "create or reuse?" question** (step 3) and say which project you picked, with enough to spot a wrong one: *"Using Percy project `<name>` (org `<org>`, last updated `<updated-at>`), as named in your setup prompt."* Go to step 4 — its one question names this project again before anything is fetched or written.
     - **More than one match** (same name in two orgs, or twice in one org) → list them with org, slug and last-updated, and ask which. Nothing else.
     - **No exact match** (a typo, a different BrowserStack account, a near-miss in case or spacing) → never create or pick silently. Say it wasn't found under these credentials, list the closest names from the search (if any), and ask step 3's question with *create `<requested_project>`* as the recommendation. Don't list unrelated recently-active projects here — in a shared org they are other teams' projects.
   - Recommend **reuse** ONLY on a strong match: a project whose **name** (`attributes.name`) matches this repo, or one already referenced by `.percy.yml` / `.percy/config.yml`. A **slug**-only match is NOT strong — slugs are immutable, so a renamed/archived project keeps its old repo-like slug forever (e.g. `zz-archived-…` projects); matching on it resurrects dead projects and their tokens. Recent activity alone is also NOT grounds to recommend reuse (an active project may be someone else's — wiring builds into it is the worst failure mode). Without a `requested_project`, you may show a few recently-active projects as *options*, with their `updated-at`.
   - Otherwise recommend **create new**, named after the repo — safe default.
3. **Ask exactly once:** "Recommended: create `<repo-name>` (new). Or reuse: `<match>` (matches repo name, last updated <when>). Which?" One answer, no follow-ups. If the answer is "not now" (or neither), **stop setup cleanly**: write no config and no hook, say nothing in Percy or the repo changed beyond what was already approved, and tell the user to run `/percy-setup <name>` again when ready.
4. **Create/select the project via the API, fetch its `PERCY_TOKEN`**, and write it directly to the gitignored secrets file. Ask **once, before** creating, fetching or writing anything, naming the project and the file: *"I'll fetch `<project>`'s full-access token and save it to `<file>` (gitignored) — OK?"* Never print the token in chat. Exact contract (the create route is **org-scoped by SLUG**, and `type` is a required *attribute* meaning the project kind — NOT the JSON:API top-level type):
   ```
   POST /api/v1/organizations/<org_slug>/projects
   Content-Type: application/vnd.api+json
   {"data": {"type": "projects", "attributes": {"name": "<repo-name>", "type": "web"}}}

   GET  /api/v1/projects/<project_id>/tokens            # read the new project's PERCY_TOKEN
   ```
   Use the org **slug** (`attributes.slug` from `/user/organizations`) in the create path — the numeric org id returns `403 forbidden` here, so don't retry with the id or treat the 403 as a permissions problem.
   **After creating, set the project's default base branch to the repo's default branch** (Percy defaults to `master`; most repos are `main` — mismatch breaks baseline comparison). For `repo_role: regression-suite`, use the configured **`regression_branch`** instead — the nightly builds live there and must baseline against each other, not against a `main` that never builds:
   ```
   PATCH /api/v1/projects/<project_id>
   {"data": {"type": "projects", "id": "<project_id>", "attributes": {"default-base-branch": "<repo default branch>"}}}
   ```
   **Pick the `master` (full-access) token** from that list — token roles are `master`, `write_only`, `read_only`. The plugin's `PERCY_TOKEN` must be the master token: `write_only` works for `percy exec` uploads but **403s on the review loop's reads** (builds/snapshots/comparisons), which breaks `/percy-review`/`/percy-gate`. Don't probe-and-swap — select `attributes.role == "master"` directly.
   Valid `attributes.type` values: `web` (this plugin's case), `app`, `automate`, `generic`. A 400 "param is missing: type" means the type attribute is absent/misplaced — it belongs inside `attributes`. POSTing to bare `/api/v1/projects` is not the create route.

Only when BrowserStack creds are absent does the browser walkthrough below apply.

**No BrowserStack creds, but a `requested_project`?** The user came from the dashboard and has a BrowserStack account, so offer the fast path first: ask to add `BROWSERSTACK_USERNAME=` / `BROWSERSTACK_ACCESS_KEY=` placeholder lines to the gitignored secrets file (same rules as "Persist it locally" below; values from BrowserStack → Account → Settings (browserstack.com/accounts/settings)), let the user fill them **in their editor**, load them without printing them (`set -a; . "<absolute path>/.env"; set +a; <command>` in one shell call), and run the fast path above. If your permission rules won't let you read the file, say so and ask the user to export the two variables in the terminal that starts you, then restart you. Don't work around the rule. One pair of credentials covers the project token, approvals and smart-debug. If they'd rather not, fall back to the `PERCY_TOKEN` walkthrough below.

**Check for an existing token first** — in this order, stop at the first hit:
1. The shell environment (`PERCY_TOKEN` already exported).
2. The project's local secrets files — follow the suite's own convention: `.env`, `.env.local`, `.env.test`, `.envrc` (direnv), `.secrets`, `.percy/.env`, `cypress.env.json` (Cypress suites) — `.gitignore` often names the one in use — grep for `PERCY_TOKEN`. If found but not loaded, wire the loading rather than asking for the token again.

**If none found, walk the user through getting one** — sized to where they are:

**Brand new to Percy (no project yet):**
1. Sign in at [percy.io](https://percy.io) with your BrowserStack account (create one if needed — free tier exists).
2. **Create a Web project** (New Project → name it after this repo).
3. Open **Project Settings** → copy the project's **full-access** token as `PERCY_TOKEN` — not a write-only one. A write-only token uploads builds but can't read them back, so `/percy-review` and `/percy-gate` would fail (the probe below catches it).

**Has a Percy project:** dashboard → the project (`requested_project`, if one was passed) → Project Settings → copy the **full-access** token as `PERCY_TOKEN` (not a write-only one).

**Persist it locally — the agent must never see the token.** Preference order:
1. **Existing project secrets file first** — in this order: a secrets file that exists and is gitignored (`.env`, `.env.local`, `.envrc`, `.secrets`, `.percy/.env`); else a secrets path `.gitignore` already names but that doesn't exist yet (e.g. `.secrets`) — create it; only then option 2. Add a `PERCY_TOKEN=` placeholder line **there** — it's already part of the project's conventions and loading. Verify it's gitignored before touching it; if it isn't, warn and don't put a secret in it.
2. **No secrets file? Create a gitignored `.env`** with the placeholder, ensure `.gitignore` covers it, and wire loading if the project has a convention (direnv, dotenv, `source .env` in the test script).
3. **Shell profile — last resort only** (pollutes the user's global shell with a per-project secret): the user adds `export PERCY_TOKEN=web_xxx` themselves.

In every path the user pastes the actual value **in their editor**, never in chat; the agent writes only the placeholder, then verifies via the probe call.

**Never put the token in `.percy.yml` or any committed file.** `.percy.yml` is *snapshot configuration* (widths, ignore-regions — created via `percy config:create`) and is committed to the repo; the token is a secret and lives only in the environment (locally) or a CI secret (in CI).

**CI (optional, for hands-off day-to-day runs):** the same token goes in the CI provider's secret store — e.g. GitHub → repo **Settings → Secrets and variables → Actions → New secret → `PERCY_TOKEN`** — and the workflow exposes it on the test step:
```yaml
- run: npx percy exec -- <test command>
  env:
    PERCY_TOKEN: ${{ secrets.PERCY_TOKEN }}
```
Guardrails on this — it is a convenience, **never a prerequisite**:
- **Not a fallback for local-build trouble.** If a local build fails to launch the browser, that is a percy-Chromium issue (`/percy-run-build` Step 2 resolves it), **not** a reason to set up CI. Never reason "local won't work → wire CI." For local or demo runs, `/percy-run-build` is the intended path.
- **Only wire CI if the repo already has `.github/workflows/`** — add the env line to the existing test job. Do **not** create a new/parallel workflow unless the user explicitly asks.
- **Never write the token as a secret non-interactively** (`gh secret set …` with a real token). Direct the user to paste it in the provider UI, or scaffold the workflow and let them add the secret themselves — a master token must not be piped into a secret store by the agent.

Test it with a probe call:
```
curl -sS -H "Authorization: Token token=\"$PERCY_TOKEN\"" -H "User-Agent: $PERCY_PLUGIN_UA" \
  "https://percy.io/api/v1/builds?page%5Blimit%5D=1"
```
A 200 response confirms the token works and can read builds. 401 → wrong or mistyped token. 403 → usually a **write-only** token: ask the user to swap in the project's full-access token (same Project Settings page). Always send the plugin User-Agent (see above).

### 1b. Check GitHub access (gh CLI)

Three workflows lean on GitHub: `/percy-visual-intent` (writes the intent section into the PR), `/percy-watch` (Path B watches the PR's Percy check), and regression reviews (harvesting merged-PR intent). Check `gh auth status` now, once, so the user isn't surprised mid-flow:

- **Authenticated** → note it in config and move on.
- **Missing/unauthenticated** → say what still works and what degrades — the plugin stays functional: intent is saved to `.percy/intent-<branch>.md` instead of the PR, watch uses direct Percy-API polling (Path A), and regression harvest falls back to commit messages. Offer `gh auth login` to unlock the full flow; don't block setup on it.

### 1c. BrowserStack user credentials (approve/reject)

**BrowserStack credentials (approve / flag / network-logs).** These are your **BrowserStack** username + access key — from BrowserStack → Account → Settings (browserstack.com/accounts/settings) — in `BROWSERSTACK_USERNAME` / `BROWSERSTACK_ACCESS_KEY`, the same pair the BrowserStack SDKs use (so teams on BrowserStack Automate usually have them set already). The older names `PERCY_USERNAME` / `PERCY_ACCESS_KEY` are still accepted: use whichever pair is set. Look in `.percy/.env` and the repo's other gitignored secrets files (`.env`, `.env.local`, `.envrc`) first, then the shell environment. **People often have more than one BrowserStack account, so check the pair can see this project before relying on it:** `GET /api/v1/builds/<build id>` with HTTP Basic auth must return 200. If the first pair gets 401/403 and another pair is available (e.g. `BROWSERSTACK_*` in the shell vs `PERCY_*` or the repo's `.percy/.env`), try that one. If none can, say so plainly — *"Your BrowserStack credentials (`<username>`) don't have access to this Percy project — use an account in the project's Percy organization"* — and continue in recommendation mode. Never ask the user to paste credentials into the chat.


Approving/rejecting builds and smart-debug reads use these — one-time. `/percy-gate`'s approve/reject (`POST /reviews`) and `/percy-review`'s network-logs probe authenticate with **`BROWSERSTACK_USERNAME` + `BROWSERSTACK_ACCESS_KEY`** (HTTP Basic), not the project `PERCY_TOKEN` — a project token returns 403 on those endpoints.

**Check for existing creds first** — same order as Step 1: the shell environment (`BROWSERSTACK_USERNAME` + `BROWSERSTACK_ACCESS_KEY` already exported), then the same project secrets files (`.env`, `.env.local`, `.env.test`, `.envrc`, `.secrets`, `.percy/.env`, `cypress.env.json`) — grep for both names. If found but not loaded, wire the loading rather than asking again.

**If missing, guide the user:** BrowserStack → Account → Settings (browserstack.com/accounts/settings) — the username and access key are shown together there. Persist `BROWSERSTACK_USERNAME=` / `BROWSERSTACK_ACCESS_KEY=` placeholder lines to the **same gitignored secrets file** Step 1 used — the user pastes the actual values **in their editor**, never in chat; the agent writes only the placeholders.

**Verify with an authed probe:**
```
curl -sS -o /dev/null -w "%{http_code}" -u "$BROWSERSTACK_USERNAME:$BROWSERSTACK_ACCESS_KEY" -H "User-Agent: $PERCY_PLUGIN_UA" \
  "https://percy.io/api/v1/network-logs?comparison_id=<any recent comparison id>"
```
Any **non-401** response confirms the creds are live (a 404/422 on a stale comparison id still proves auth). If the project has no comparison yet (cold start), skip the probe and say so — the creds get exercised on the first gate action.

Stamp the result as `write_creds_verified: true | false` in `.percy/config.yml` (Step 5). Don't block setup on it — reads work with `PERCY_TOKEN` alone; `/percy-gate` will just point back here when it needs to approve/reject.

### 2. Note MCP availability (informational)

This plugin's v0.1 calls REST directly. If the BrowserStack MCP server is configured for this IDE, note it in the config (we'll switch the plugin to MCP-primary in v0.2). MCP-availability does not change v0.1 behavior.

If the user wants to install MCP anyway:
> ```json
> {
>   "mcpServers": {
>     "browserstack": {
>       "command": "npx",
>       "args": ["-y", "@browserstack/mcp-server@1.2.15-beta.2"],
>       "env": {
>         "BROWSERSTACK_USERNAME": "<username>",
>         "BROWSERSTACK_ACCESS_KEY": "<access_key>"
>       }
>     }
>   }
> }
> ```

### 3. Identify the project

If Step 1 selected the project (a `requested_project` match, or the user's create/reuse answer), that's it. Otherwise, from the probe response in step 1, the first build's relationships tell you the project. Or extract `attributes.web-url` (looks like `https://percy.io/<org>/<project-slug>/builds/<id>`) and parse the slug.

Store the project slug. Skills downstream use it for branch-scoped queries.

### 4. Detect AI tier

Find one recent finished build:
```
GET /api/v1/builds?filter[branch]=<any active branch>&page[limit]=5
```

Pick the most recent with `attributes.state === "finished"`. Inspect `attributes.ai-details`:

| Signal | Verdict |
|---|---|
| `total-comparisons-with-ai > 0` OR `summary-status === "ok"` | **AI enabled** ✅ |
| `total-comparisons-with-ai === 0` AND `summary-status` missing | likely AI off / free tier |
| No recent builds | ask user once |

**Do not gate on `ai-details.ai-enabled`** — that field is the AI-auto-approve toggle, not whether AI is available. Builds with `ai-enabled: false` still produce AI classification.

### 4b. Detect baseline state (cold start)

Percy's AI verdicts only mean something once there's an **approved baseline** to diff against. Detect whether this project is cold (no baseline yet) so the review loop can explain it instead of returning a confusing NO-AI result later.

From the recent-builds probe (Step 4):
- **No builds at all** → cold start. The first build will *be* the baseline (no diffs, no AI by design).
- **Builds exist but none is approved** — check the most recent finished build: `relationships.base-build.data` is null, or `attributes.review-state` is `unreviewed` / `attributes.approved-at` is null across recent builds → no approved baseline yet.
- **A recent build is `review-state: approved` with a non-null `base-build`** → baseline established; AI diffs will work normally.

Persist the result and, if cold, tell the user up front:
> ⚠️ No baseline yet. Your first Percy build establishes the baseline; the next build on the same branch gets real visual diffs + AI classification against it (on the default base branch it doesn't need approving first). `/percy-review` will guide you through this.

### 5. Write `.percy/config.yml`

```yaml
project_slug: <slug>
project_web_url: <web-url base>          # e.g. https://percy.io/<org>/web/<project>
ai_classification_enabled: true | false  # has Percy AI tier been used on this project
has_approved_baseline: true | false      # false = cold start; first build will be the baseline
write_creds_verified: true | false       # BrowserStack user creds (approve/reject + smart-debug) probed OK — Step 1c
repo_role: app | regression-suite | both # how the PR loop vs regression triage applies here
regression_branch: <name> | null         # branch scheduled/regression runs build on (e.g. pre_prod)
regression_branches: [<name>, ...]       # optional — several regression branches (one per environment); supersedes regression_branch
app_repos: [owner/name, ...]             # regression-suite only: repo(s) the app code lives in (intent harvest); [] = no access
change_context: repos | percy-only        # regression-suite only: percy-only when the QA team can't read the app's code
change_sources: [release-notes, jira]    # percy-only: what else can explain a release (asked at triage); [] = Percy AI only
jira_release: { project: <KEY> }          # if change_sources includes jira
mcp_available: true | false              # informational; plugin uses REST regardless
install_channel: marketplace | install-sh | install-sh-copilot | manual  # how the plugin was installed (User-Agent)
install_id: <8 hex chars>                # anonymous, random, per repo (User-Agent) — keep the existing value if present
detected_at: <ISO timestamp>
```

**Gitignore the plugin's local files** when writing config: `.percy/config.local.yml` (per-person settings, e.g. a personal bug-reporting route) and `.percy/triage/` (working files for big builds). `.percy/config.yml` itself is meant to be committed.

**`install_channel` / `install_id`** feed the plugin User-Agent (see the top of this skill). `install_channel`: read `.percy/.install-channel` if `install.sh` wrote one (`install-sh` / `install-sh-copilot`); otherwise `marketplace` when running as the Claude Code plugin, else `manual`. `install_id`: generate once with `openssl rand -hex 4` (any 8 random hex chars) and **never regenerate it** on later setup runs — it lets Percy count distinct repos without identifying anyone.

If `ai_classification_enabled: false`, warn the user that `/percy-review` and `/percy-gate` will degrade to NO-AI mode (surfacing diff counts without classification).

> Note: the plugin is Percy-AI-native — verdicts run on Percy's AI text outputs (`change_reason`, `change_description`) reconciled against the developer's code context. No additional host-agent capability is required.

### 6. Hook the loop into the repo's agent workflow (the actual "install")

Writing config isn't enough — nothing yet makes the visual loop *happen* on the next UI change. The hook is the **repo's agent-instructions file** (`CLAUDE.md` / `AGENTS.md`), which every host agent reads on every session. The hook is **role-aware** — pick the section matching `repo_role` and offer to append it (append, never clobber other content).

**For `repo_role: app`** (the PR loop):

```markdown
## Visual review (Percy)
<!-- percy-hook v3 role=app -->

This repo uses the Percy Visual Testing plugin. When you change UI code:
1. Before/while opening the PR, run `/percy-visual-intent` (it injects the intent section and auto-starts `/percy-watch`).
2. The watcher runs `/percy-gate` automatically when the Percy build finishes — don't merge UI changes before the gate passes.
3. If you skipped intent and a build already exists, run `/percy-gate` directly.
4. If this repo's CI doesn't run Percy, run `/percy-run-build` after pushing — the watcher can't watch a build that never starts.
```

**For `repo_role: regression-suite`** (substitute the configured `regression_branch`):

```markdown
## Visual review (Percy)
<!-- percy-hook v3 role=qa -->

This repo is a Percy regression/QA suite. Morning triage: run `/percy-gate` — it resolves the latest build on `<regression_branch>`, classifies every diff (explained by what shipped / dynamic noise / looks deliberate / anomaly), and one confirm approves an all-explained run.
```

(`repo_role: both` → include both blocks under the one heading, marked `<!-- percy-hook v3 role=both -->`.)

**Upgrade, don't skip.** The `<!-- percy-hook v3 role=… -->` comment is the version **and role** marker. If the file already has a "Visual review (Percy)" section that is **older, markerless, or marked for a different role** (e.g. `install.sh` wrote the `role=app` block into what turns out to be a QA suite, or a `v2` block from an earlier release), **replace that section in place with the matching v3 block above** — don't skip it as "already present," and don't append a duplicate. Only skip when the existing marker is `v3` **and** its role matches `repo_role` (`regression-suite` ↔ `role=qa`).

With this in place the workflow is hands-off: the developer (or their agent) just changes UI code and opens a PR — intent, watching, review, and gating chain automatically. Without it, every step is a manual invocation.

## Output

Print a one-line summary:
> Percy setup complete. Project: `<slug>`. AI classification: enabled. Workflow hook: written to CLAUDE.md. MCP: available.

If anything failed, surface the actual blocker — do not pretend setup succeeded.
