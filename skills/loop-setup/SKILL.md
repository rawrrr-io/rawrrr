---
name: loop-setup
description: Set up where the rawrrr feedback loop works on tickets (SPEC §11.11) - `local`, a runner on this computer that works each ticket in its own small virtual machine, or `action`, GitHub Actions in the code repo - and prove that it can fix something there. Writes and tests the environment file .rawrrr/env.yml, sets the loop mode, the autonomy and the safety net, then sends a test ring. Every choice is a question with a recommendation. Also embeds rawrrr into an agent loop the team already runs, and looks after the older wake-up modes (routine, terminal, daemon, webhook). Use when the user runs /rawrrr:loop-setup, asks to "set up the rawrrr loop", "make the loop run by itself", "install the runner", "fix tickets on my Mac", "run the feedback loop in GitHub Actions", "why isn't this project ready", "write .rawrrr/env.yml", or wants to change how the loop runs; also "embed rawrrr into my loop", "adopt my loop", "use my existing agent", "plug rawrrr into my cron / workflow / routine / agent", "rawrrr webhook".
argument-hint: "[local|action|env|adopt|routine|terminal|daemon|webhook]"
---

# Set up the loop

rawrrr knows when there is work: it files the reports and receives GitHub's webhooks. It **rings**
the loop then, so nothing polls. A ring is a doorbell: project, reason, issue number, sequence
number, time. Never reporter text. The loop takes its work from `rawrrr-cli next`.

| Mode | Where tickets are worked | Good for |
|---|---|---|
| `local` | This computer, by the runner; each ticket in its own virtual machine | The fastest result, a Claude subscription, commits signed with the user's own key |
| `action` | GitHub Actions in the code repo | Teams that want nothing running on their computers |

They are separate choices, and neither steps in for the other. `$ARGUMENTS`: a mode name skips that
question; `env` goes straight to section 4; `adopt` to [adopt.md](adopt.md); `routine`, `terminal`,
`daemon` and `webhook` to [old-modes.md](old-modes.md).

## Rules

- **Every choice is a wizard question** (`AskUserQuestion`): 2–4 options, the recommended one first
  with "(Recommended)" at the end of its label, each question saying what you found so it stands on
  its own, related questions together (up to 4 per call), a `preview` when there is something to
  compare (a file). "Other" is always there; don't add it. Never ask in free text what a question
  can ask, and never ask what you could find out.
- **Never ask for, read, print or paste a secret** (rawrrr token, Claude token or key, dispatch
  token). The user pipes it from where it is into a command, in their own terminal or with `!` here;
  or uses the dashboard. If the user pastes one anyway: don't repeat or use it; tell them to revoke
  it and store a new one the safe way.
- **Unattended runs ask nothing.** Started by `claude -p` or a routine: report what is set up
  (`rawrrr-cli loop show`, `rawrrr-cli runner status`) and stop.
- `rawrrr-cli` is on PATH while the plugin is enabled; otherwise `node "${CLAUDE_PLUGIN_ROOT}/bin/rawrrr-cli"`.
  Add `--json` when you parse output. Exit 2 is an error: read the message.
- **One login per server, chosen per repo.** `rawrrr-cli doctor --json` first; no token → `rawrrr-cli
  login` from the repo root (the user approves in the browser; 10-minute Bash timeout). It reuses a
  working token. Never set `RAWRRR_CONFIG_DIR` per project, never copy a token out of the credentials
  file, and don't log in again to "fix" a 401: `rawrrr-cli whoami` says which server was asked and why.

## 1. Look before you ask

```sh
rawrrr-cli config --json            # projects and their settings.loop (mode, autonomy, calibrationRemaining)
rawrrr-cli loop show --json         # the workspace's older wake-up mode, safety net, last ring
rawrrr-cli runner status --json     # exit 1: no runner is running here
rawrrr-cli runner doctor --json     # what this computer has and lacks for `local`
rawrrr-cli loop discover --json     # agent loops that already run here or in the repo (read-only)
```

Say in one line what is set up now ("Runner: not installed; loop: off on 2 projects; no
.rawrrr/env.yml").

**Running this again must change nothing that is right**, and brings the rest up to this plugin's
version, keeping the user's choices:

| Set up | Check | When it is behind |
|---|---|---|
| Runner | `runner status --json` → `version` against `rawrrr-cli --version` | `rawrrr-cli runner install` (new program, same settings; tickets go on from their last step). No question. |
| Environment | `runner doctor` → `environment of …` | Section 4, from the step that failed |
| `action` workflow | `loop check-action --repo <o/r> --json` → `upgrade.status`, `.reasons`, `.command` | Run `upgrade.command`, show the difference to the committed file, ask `Open the upgrade PR (Recommended)` / `Show me only`. Keep their own edits that still apply and say which. |
| `routine`, `terminal`, `daemon`, `webhook` | `loop show` → `mode` | It keeps working for now. Say once that it is an older mode, and offer `local` or `action` as the first options below; if they stay, [old-modes.md](old-modes.md). |

Everything current and no change asked for: say so and stop.

If discovery found a loop of the team's own (`"loop": true`, not rawrrr's), it can take over instead
of a second one starting: [adopt.md](adopt.md).

## 2. First screen: one call, up to 4 questions

1. **Where should tickets be worked?** (header "Where")
   - Recommend `action` when the repo already runs Claude in GitHub Actions, or when `runner doctor`
     says this computer can't run sandboxes; otherwise `local`.
   - `local`: "This computer. Each ticket gets its own virtual machine that sees nothing of your
     files, and is deleted afterwards. Works while the computer is on." `action`: "GitHub Actions in
     <repo>. Nothing runs here; slower to start." When discovery found their own loop, a third:
     `Use my existing loop`, naming it.
2. **What may the loop do?** (header "Loop mode"), for the projects in scope (name them): `triage`
   (Recommended to start: sorts, answers, asks; no code), `full` (also writes fixes and asks before
   shipping), `off`.
3. **Who decides?** (header "Autonomy"), used only with `full`: `ask` (Recommended: a person
   approves before anything ships), `review`, `unattended` (small safe fixes ship by themselves when
   every guard passes). The first 10 tickets of a project run at `ask` whatever is chosen.
4. **Safety net** (header "Safety net"), used only with `action` (the runner looks at the queue every
   6 hours by itself): `6h` (Recommended: finds what no ring covered), `daily`, `off`. Then
   `rawrrr-cli loop set --safety-net <…>`.

Loop mode, autonomy and budgets are project settings in the dashboard: give the exact link
(`<server>/app/p/<id>?tab=loop`) and say what to pick. Don't claim you changed them.

## 3a. `local`: the runner

1. Go through `rawrrr-cli runner doctor` and fix what it says, one thing at a time:
   - **Claude token missing.** The user runs `claude setup-token` in their own terminal (it opens the
     browser), copies what it prints and gives it to the runner without showing it to you:
     `pbpaste | rawrrr-cli runner token` (Linux: `wl-paste | …`). It is kept in the Keychain or the
     keyring, and only Claude Code inside a sandbox gets it. It is good for a year. Say this too, plainly: a
     ticket is written by strangers, and one that takes Claude over can reach this token inside the sandbox.
     The sandbox reaches only Claude's API and the hosts in `.rawrrr/env.yml`, and Claude's words go to
     reporters only as short plain sentences, but a patient attacker could still spell something out in
     words. That is why it is a token that is good for Claude and nothing else, and that they can revoke at
     any time in their Claude account settings.
   - **GitHub login**: `gh auth login`. **Commits**: the runner commits as the user, with their own
     Git name and signing. If their signing asks for approval (a phone, a key), say when: after
     each **Ship it**, not before.
2. Ask in one call, with the computed defaults shown (`rawrrr-cli runner settings`):
   - **Install the runner now?** (header "Runner"): what it is ("A background service of your
     account, never root. It starts when you log in, downloads Lima and a Linux image (about 1 GB)
     into `~/.rawrrr`, and starts virtual machines only when there is work"). `Install (Recommended)`, `Not now`.
   - **How many tickets at once?** (header "At once"): the computed number (Recommended), 1, or more
     when memory allows; each takes the memory `.rawrrr/env.yml` says, 4 GB by default.
   - **Keep one sandbox ready?** (header "Ready"): `No (Recommended)`: "one starts as soon as
     somebody opens the report form, and nothing runs in between"; `Always one`: "the first ticket
     starts about 10 seconds sooner; 4 GB stay in use".
3. After a yes: `rawrrr-cli runner install`, then `rawrrr-cli runner settings max-wip=<n> min-idle=<n>`.
   Say in one line that they, and only they, can then see and pause this computer from the Live page, also on a
   phone, and that `runner settings remote=off` ends that.
   The install fetches the sandbox's network gateway from this plugin version's GitHub release and checks
   it. If it says the release has none, stop there and tell the user; `--egress FILE` takes a copy they
   built or got themselves. Never look for one elsewhere.
   Leave `push` at `on-ship`: a fix leaves this computer only after **Ship it**. Only when the user asks for
   a pull request to look at earlier: `runner settings push=when-ready`, after saying what it means: "every
   fix is pushed as soon as it is written, so your CI runs, with its secrets, on code nobody approved yet".
4. `rawrrr-cli loop set --project <id> --mode local`, for each project in scope: the runner works on those
   projects and no others. Then
   `rawrrr-cli runner status` must say it is connected. If the workspace had an older mode, switch it off only
   now, so that nothing is worked twice: `rawrrr-cli loop set --mode none` (and
   `rawrrr-cli daemon uninstall` for the old daemon).
5. Section 4.

## 3b. `action`: GitHub Actions in the code repo

Each ticket is one run: a `work` job where Claude writes the patch without any right to change the
repo, then a `publish` job without Claude that opens the pull request and, after **Ship it**, merges.

1. The code repo: from `rawrrr-cli config` (`codeRepo`, else `issueRepo`); if several, ask which.
2. `rawrrr-cli loop check-action --repo <owner/name> --json` checks with the user's `gh`: the secrets
   (**names only**), the workflow file, `.rawrrr/env.yml`, whether Actions may open pull requests, and
   which checks and deploys can't be started from Actions. Fix what it lists, in this order.
3. **Secrets.** The user types `gh secret set <NAME> -R <owner/name>` in their own terminal; it asks for
   the value without showing it. Never ask for a value:
   - The Claude token of `claude setup-token` (or an API key), under the name `check-action` gives.
     The Claude GitHub App isn't needed.
   - `RAWRRR_TOKEN`: an agent token from the dashboard.
   - Optional: `RAWRRR_GH_TOKEN` when checks or deploys should start by themselves after a push;
     `RAWRRR_READ_TOKEN` only when tickets live in another private repo.
4. **Workflows without `workflow_dispatch`** (listed by the check): without `RAWRRR_GH_TOKEN`, GitHub starts
   nothing after a push or merge made by a job, so offer a small PR that adds that trigger.
5. **Say what doesn't work here** when it applies: a repo that requires signed commits can't be served;
   on a **public** repo everybody can read a patch for a day before it is approved; a job's network
   isn't limited the way a local sandbox's is.
6. Ask **How should the dispatch token reach rawrrr?** (header "Token"). It is a fine-grained GitHub
   token with **Contents: write on `<owner/name>` only**. `From my secret manager (Recommended)`: the user
   pipes it into `rawrrr-cli loop secret`; `In the dashboard`; `Later` (nothing starts until then).
7. Section 4 up to "Write": the environment file. The readiness test needs a runner; without one,
   say that the file is untested until the first job has run.
8. Workflow file missing or not today's: `rawrrr-cli loop workflow` prints it. Ask **Open a PR adding
   .github/workflows/rawrrr-loop.yml?** with the file as the `preview` (`Open the PR (Recommended)`,
   `Show me only`). Every action and the plugin are pinned to a commit; running it again updates the
   pins. After a yes: branch, the file exactly as printed, a PR the way the repo does it. It works once
   merged.
9. `rawrrr-cli loop set --project <id> --mode action`, for each project in scope. Budgets, autonomy
   and tickets at a time are on the project's Loop tab, not in the workflow.

## 4. The environment file, and the proof

`.rawrrr/env.yml` on the default branch says what a sandbox needs to build and test the project.

1. **Look.** `rawrrr-cli runner env init --json` reads CI workflows, lockfiles, tool versions, compose
   files and the *names* in `.env.example`, as plain code. It returns a proposed `file`, what it
   `found` and what is still `open`. Fill in what code can't tell from the README and the scripts.
   **Never open a real `.env`** or any other file with values in it. `env` in the file holds test
   values that everybody who reads the repo may see; the file is refused when one looks real.
2. **Ask once.** One call with the whole file as the `preview`: which checks count, and for each
   thing a sandbox can't have (a production database, a paid API) what stands in: an emulator, a
   fake, or leaving that check out. State what was detected; don't ask about it.
3. **Write** `.rawrrr/env.yml` in the working tree and prove it:

   ```sh
   rawrrr-cli runner env check --file .rawrrr/env.yml --json    # minutes the first time; use a 10-minute timeout
   ```

   It works as a ticket would: a fresh sandbox with a ticket's network, the build from a clean clone,
   every check on the untouched code, then a syntax error in a file each check covers, which must
   turn it red. The code comes from the default branch on GitHub.
4. **Repair**, at most 5 rounds: read the failing step's note, correct the file, test again. You may
   add a tool, a package, a service, memory or time. **Ask before** adding a network host or leaving
   out a check, and never remove a failing check to get a pass. A check that already fails on the
   default branch is the project's own problem: say so. "Stays green with a syntax error" means the
   check tests nothing; show which.
5. **Say the result** in one line: *ready*, *ready with gaps* (what is left out and why), or *not
   ready* (the step, the end of its log, what to do).
6. **Hand over** as the project takes changes (a PR, usually) with the file and the result. The runner
   reads the default branch only (or the "Branch for fixes" that the project's Loop tab names), so it counts once merged. Until then the loop sorts and answers but
   writes no fixes.

## 5. Test ring

Ask **Send a test ring?** (`Send it (Recommended)`, `Skip`). It files nothing.

```sh
rawrrr-cli loop test --wait --json      # exit 0: it works; exit 1: `error` says why not
```

It waits until the woken run is through and says what it did; tell the user that, not only that it rang.

- `local`: a few seconds. The runner on this computer heard the ring and read the queue: what it works on
  now, whether each project is ready, or what is in the way (no Claude token, paused, a full disk).
- `action`: some minutes; use a 10-minute timeout. The outcome of the run in GitHub Actions, with its link.

## 6. Finish

Say where tickets are worked now, whether the project is ready, what is left for the user (loop mode
in the dashboard, the PR to merge, a token "later"), and where to look: the project's Queue, or
`rawrrr-cli runner status` and `rawrrr-cli runner logs <issue>`, which shows how long every step took.

Undo: `rawrrr-cli loop set --project <id> --mode none`, `rawrrr-cli runner uninstall` (`--data` also deletes
images, logs, saved work and the Claude token) and `rawrrr-cli runner token --clear`; for `action`, `rawrrr-cli loop set --mode none`,
`rawrrr-cli loop secret --clear` and deleting the workflow file.
