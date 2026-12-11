# Set up Percy visual testing — instructions for your coding agent

You are a coding agent. The user pasted a prompt like:

> Set up Percy visual testing in this repo for Percy project "checkout-web" by following <this page>

Follow this page top to bottom. It installs the Percy Visual Testing plugin (**Beta**) for you, connects this repo to that Percy project, runs a first build, and shows the user their first visual diff. People can read it too — it is the whole plan.

Every Percy workflow below is a plugin skill. "Run `/percy-setup`" means: in Claude Code or Copilot Chat, the slash command; anywhere else, read that skill's file and follow it (section 3 says where the files are).

---

## 1. Tell the user what will change, then work this way

Before anything else, tell the user in a few lines:

- **Plugin files** in this repo: `.percy/config.yml` and a short "Visual review (Percy)" section in `AGENTS.md`, plus — Claude Code: `.claude/settings.json` (the skills themselves stay in Claude Code's plugin cache); other agents: the skills in `.percy/skills/`, a one-line `GEMINI.md` pointer and, for Copilot, `.github/prompts/`.
- **Percy itself:** the Percy SDK and `@percy/cli` as dev dependencies, a `.percy.yml`, and a few `percySnapshot()` calls in existing tests (a static site with no tests gets a list of page URLs to snapshot instead).
- **Credentials** stay in the environment or a gitignored secrets file. Nothing is committed or pushed unless they ask.

How you work, throughout:

- **Ask before** each install, before creating or editing a secrets file (`.env` and the like), and before adding snapshots. Show the command or the change first.
- **Never ask for a token, access key or password in chat**, and never print one, log one, or type its value into a command, a URL or a committed file — refer to it by its variable name. The user types secret values in their editor.
- **Keep the user's permission prompts on.** Don't switch to an auto-approve or skip-permissions mode for any of this.
- **Nothing global without asking:** no global package installs, shell-profile edits or user-level settings.
- **During this setup, never approve or reject a Percy build.** Explain the choice; the user makes it in Percy. (Later, `/percy-gate` can do it, but only after the user says yes.)

## 2. Work out which agent you are

| You are | Agent id | Install with (section 3) |
|---|---|---|
| Claude Code (`CLAUDECODE=1` is set) | `claude-code` | Claude Code |
| GitHub Copilot in VS Code, JetBrains or Visual Studio | `copilot-vscode`, `copilot-jetbrains`, `copilot-vs` | Copilot |
| GitHub Copilot CLI | `copilot-cli` | Copilot |
| Cursor | `cursor` | Other agents |
| Codex | `codex` | Other agents |
| Gemini CLI (`GEMINI_CLI=1` is set) | `gemini-cli` | Other agents |
| Gemini Code Assist (agent mode) | `gemini-code-assist` | Other agents |
| Antigravity | `antigravity` | Other agents |
| Anything else, or unsure | `unknown` | Other agents |

The plugin sends this id in its User-Agent (no personal data); `/percy-setup` handles that.

## 3. Install the plugin (ask first)

**Claude Code** — project scope, so it lives in this repo's `.claude/settings.json` and nothing is added to the user's global settings; Claude Code keeps the downloaded plugin in its own plugin cache, as for any plugin. If they commit that file, teammates get the plugin too:

```bash
claude plugin marketplace add "https://github.com/percy/percy-visual-testing-agent.git" --scope project
claude plugin install percy-visual-testing@percy-visual-testing --scope project
```

The `/percy-*` commands appear once the user types `/reload-plugins` (you can't type it for them). Ask them to, or carry on now by reading the installed skill files: `<Claude config dir>/plugins/cache/percy-visual-testing/percy-visual-testing/<version>/skills/<skill>/SKILL.md` (the config dir is `$CLAUDE_CONFIG_DIR`, default `~/.claude`; `<version>` is the only folder there). If the `claude` command isn't on your PATH, ask the user to run the same two commands as `/plugin marketplace add …` and `/plugin install …` in the chat box.

**Everyone else** — download the installer, offer to show it, then run it. It only writes inside this repo. Needs `bash` and `curl` (macOS, Linux, WSL or Git Bash):

```bash
curl -fsSL https://raw.githubusercontent.com/percy/percy-visual-testing-agent/main/install.sh -o "${TMPDIR:-/tmp}/percy-install.sh"
```

Then the line for your agent:

- **Copilot:** `bash "${TMPDIR:-/tmp}/percy-install.sh" --copilot`
- **Other agents** (Cursor, Codex, Antigravity, Gemini, anything else): `bash "${TMPDIR:-/tmp}/percy-install.sh"`

**QA / regression-suite repo** (an automation suite with no app source, used to triage scheduled runs): add `--qa` to that line. If unsure, leave it off — `/percy-setup` asks when it sees the signal.

After `install.sh`, the skills are in `.percy/skills/<skill>.md`. Copilot Chat also gets `/percy-*` commands; in every other agent, "run `/percy-X`" means read `.percy/skills/percy-X.md` and follow it.

## 4. If you can't install

If you can't run shell commands, or the install fails or is declined, follow the skills straight from their files — start with `percy-setup`, which names the others:

```
https://raw.githubusercontent.com/percy/percy-visual-testing-agent/main/plugins/percy-visual-testing/skills/<skill>/SKILL.md
```

Nothing is saved for the next session that way; say so. If you can't read URLs either, stop and tell the user to use **Standard integration** in the Percy dashboard instead.

## 5. Connect the project, integrate, first build

1. **Run `/percy-setup` with the project name from the prompt** (Claude Code: `/percy-setup checkout-web`). It connects the project first. When exactly one Percy project has that name, setup uses it without asking "create or reuse?". Every other confirmation stays.
2. **Credentials, in this order:**
   - The environment: `BROWSERSTACK_USERNAME` and `BROWSERSTACK_ACCESS_KEY` already set → tell the user which username you found (never the key) and use it once they confirm.
   - Otherwise ask to add empty `BROWSERSTACK_USERNAME=` / `BROWSERSTACK_ACCESS_KEY=` lines to the repo's gitignored secrets file — the one `.gitignore` already covers (`.env`, `.secrets`, …), or a new `.env` after adding it to `.gitignore`. The user fills them in their editor, from BrowserStack → Account → Settings.
   - Load them in the same shell call as the command that needs them, without echoing them: `set -a; . "<absolute path to the file>"; set +a; <command>`. If your permission rules block reading the file, don't work around it: ask the user to export the two variables in the terminal that starts you, and restart.
   - Setup then asks once, naming the project and the file, before it fetches the project's `PERCY_TOKEN` and saves it there. It never appears in chat.
3. **Integrate the SDK.** On a repo with no Percy yet, setup then offers `/percy-integrate`: it detects the test framework, installs the matching Percy SDK, and proposes the first `percySnapshot()` calls for the user to approve. A static site with no tests gets `@percy/cli` and a list of page URLs to snapshot instead.
4. **Run the first build** with `/percy-run-build`. It wraps the project's own test command. Share the build link and tell the user: **this build is your baseline** — the screenshots later builds are compared against — so it has no diffs by design. It may show as waiting for review; nothing needs approving yet — the next build on the same branch compares against it either way.

## 6. Make a small change and show the first diff

A first build has nothing to compare, so this is the step where Percy proves itself on the user's own app. Offer it; the user can skip it.

1. **Pick the change by repo type, propose it, and make it only after a yes:**
   - **App repo** (the UI's code is here): change one visible thing, for example a button's colour.
   - **QA / test-suite repo** (no app code, or the user would rather not touch it): simulate a bug in the screenshot only, from the test script. Add Percy's per-snapshot custom CSS to **one** snapshot call (`percyCSS` in the JavaScript SDKs, `percy_css` in Python and Ruby; check the installed SDK's README for the exact name) with a block like this, which puts a red box on the page that the app never drew:

     ```css
     body::after { content: "Simulated bug"; position: absolute; top: 240px; left: 50%;
       transform: translateX(-50%); z-index: 2147483647; padding: 40px 56px;
       background: #d92d20; color: #fff; font: 600 20px/1.2 sans-serif; border-radius: 8px; }
     ```

     It changes only what Percy captures; the app and the test's pass/fail are untouched. For a `percy snapshot` list of URLs, add it as `percy-css:` on one page's entry. If the SDK has no per-snapshot option, put it under `snapshot:` → `percy-css:` in `.percy.yml` instead (that applies to every snapshot).
2. **Run the second build on the same branch as the first** — don't switch branches, and don't commit the change — so Percy compares it against the baseline. Share the link.
3. **Hand over to the review page.** Only the changed page needs review; Percy approves unchanged pages on its own. Tell the user what to look at, in a sentence each:
   - **The diff:** toggle the diff highlights (shortcut `d`) to see exactly what changed.
   - **AI Review**, if the project has it: Percy describes each change in plain words; it may flag the simulated block as a likely bug. Without AI Review, the highlighted diff alone shows it.
   - **Approve or reject:** reject keeps the current baseline; approve makes these screenshots the new baseline. For a change you're about to undo, reject is the natural choice — but it's the user's call, made in Percy. Don't approve or reject for them.
4. **No diffs, or everything marked "New"?** Usually the change missed every snapshot, or the second build ran on a different branch from the first. Say so, point at **Baseline details** (the ⓘ next to "Baseline from …" on the review page), and offer to try again.
5. **Undo the demo change** (or remove the custom CSS) once the user has decided, and say it's gone.

## 7. Confirm it worked, and connect the workflow (optional)

Report back: the Percy project, the build links, and the files you changed (nothing committed).

Then ask **how the team runs Percy**, and suggest only what fits. All of these are optional:

- **Reviews changes in pull requests** → connect their Git provider (GitHub, GitLab, Bitbucket or Azure DevOps) in Percy's integration settings, so builds show as checks on pull requests. The user does this in Percy; it applies to the whole project's pull requests.
- **Runs tests in a pipeline or nightly** → add Percy to CI: `/percy-setup` offers to add it to an existing CI workflow (it doesn't create new pipelines unasked); the user adds `PERCY_TOKEN` as a secret in their CI settings. QA suites usually want this one, on the branch their nightly runs build.
- **Wants to know when a build needs review** → Slack or Teams, in Percy's integration settings.

And day to day:

- **App repos:** when UI code changes, `/percy-visual-intent` records what is meant to change and `/percy-gate` reviews the build against it. The `AGENTS.md` section makes agents do this on their own.
- **QA repos:** each morning, `/percy-gate` triages the latest regression run.

## 8. If something goes wrong, or to undo

- **Troubleshooting:** run `/percy-troubleshoot` with the symptom (for example "403 on review" or "build stuck"). If it still won't work, point the user to **Standard integration** in the Percy dashboard.
- **To undo:** remove `.percy/`, the "Visual review (Percy)" section in `AGENTS.md`, the Percy line in `GEMINI.md`, `.github/prompts/percy-*.prompt.md`, `.percy.yml`, the `percySnapshot()` calls and Percy dev dependencies, and the credential lines added to the secrets file. In Claude Code, also run:

  ```bash
  claude plugin uninstall percy-visual-testing@percy-visual-testing --scope project
  claude plugin marketplace remove percy-visual-testing --scope project
  ```

  The Percy project itself stays in Percy; delete it there if it's no longer wanted.
