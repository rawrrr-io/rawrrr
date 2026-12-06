---
name: disintegrate
description: Take rawrrr.io (the tiger feedback button) off a project, as a full off-boarding in ordered, confirmed, re-runnable steps - find what is set up, stop the AI loop's wake-up (cloud routine, GitHub Action, webhook receiver or daemon) and clear its stored token, hide the tiger (one switch, no deploy) or remove the code fully (snippet, Rawrrr.log/setContext/setUser/setLanguage calls, helper, data-rawrrr attributes, CSP entries), remove the plugin entries from .claude/settings.json, sign out (revokes the token), and last, if the user wants, point to deleting the project, the workspace or the account in the dashboard. Use when the user says "remove rawrrr", "uninstall rawrrr", "disintegrate rawrrr", "offboard rawrrr", "leave rawrrr", "stop the rawrrr loop", "hide the tiger", "turn off the feedback button", "take the tiger off the site", "remove the feedback widget", or runs /rawrrr:disintegrate. The opposite of /rawrrr:integrate and /rawrrr:loop-setup. Safe to run again.
argument-hint: "[hide|remove] [--keep-project]"
---

# Disintegrate rawrrr

You undo `/rawrrr:integrate` and `/rawrrr:loop-setup` for the project in this session, in order:
find what is there, stop the loop, take the widget off, clean the repo config, sign out, and last,
if the user wants, point to deleting things in the dashboard. Arguments: `$ARGUMENTS` (`hide` or
`remove` to skip the widget question; `--keep-project`: never offer deleting the project,
workspace or account).

## Rules

- **Ordered and confirmed.** Run the steps in order. Each step asks before it changes anything,
  and each step says in one line what it found and what it did ("Loop: routine, token set →
  mode none, token erased").
- **Idempotent.** A re-run finds what is already gone and says so ("already hidden", "already
  removed", "no workflow", "not installed", "signed out") without changing it.
- **Hiding first.** For the widget, hiding is the default: instant, no code change, no deploy,
  fully reversible.
- **Never delete anything on rawrrr yourself.** Deleting a project, a workspace or an account is
  the user's call in the dashboard; you give the link and say what it removes.
- **Never touch GitHub issues, labels or the board.** Tickets already filed stay: they are the
  team's history. Say how to remove labels or the board by hand only if the user asks (step 5).
- **Never ask for, read, print or paste a secret** (rawrrr token, routine trigger token, dispatch
  token, webhook signing secret, Claude key). Name secrets, never show values. If the user pastes
  one: don't repeat or use it; tell them to revoke it.
- **Leave the app working.** Remove a rawrrr call, not the code around it: if a handler did only
  `Rawrrr.log(…)`, remove the handler only when nothing else uses it; keep every other line.
- Edit files with your own file tools, not shell one-liners (they differ between macOS, Linux and
  Windows). Commit, push, open PRs and deploy the way this project already does; this skill adds
  no rule of its own.
- **Questions are a wizard** (SPEC §11.3): every choice is an `AskUserQuestion` call, never free
  text: 2–4 options, the recommended one first with "(Recommended)" at the end of its label, each
  question saying what you found so it stands on its own ("rawrrr is visible on app.acme.com with
  34 log calls in 12 files. How do you want to take it off?"), related questions in one call (up to
  4), and a `preview` where the user compares concrete things (the files and counts to remove, the
  workflow file, the settings.json edit). "Other" is always offered by the tool.
- **Unattended runs ask nothing.** In `claude -p` or any run without a user: do only what the
  argument already chose (`hide` or `remove`, the widget step only); without one, stop and say the
  user must choose. Never stop the loop or sign out unattended.
- `rawrrr-cli` is on PATH while the plugin is enabled; otherwise use
  `node "${CLAUDE_PLUGIN_ROOT}/bin/rawrrr-cli"`. Add `--json` when you parse output.

## 1. Find what's there (read-only)

Run from the project root:

```sh
rawrrr-cli project find --json     # project, widget visibility, snippet and call counts, gaps
rawrrr-cli whoami --json           # server, workspace, token name (never the value)
rawrrr-cli config --json           # the workspace's projects and each one's settings.loop.mode
rawrrr-cli loop show --json        # wake-up mode, target, secret present (last4), last ring and fire
rawrrr-cli loop discover --json    # loops on this machine and in the repo, rawrrr's own included
rawrrr-cli daemon status --json    # installed, running
```

Then read, without changing them, `.github/workflows/rawrrr-loop.yml` and the `rawrrr` entries in
`.claude/settings.json` (`extraKnownMarketplaces.rawrrr`, `enabledPlugins["rawrrr@rawrrr"]`).

- `state: null` (not signed in) and a snippet in the code: hiding and stopping the loop need
  sign-in. Run the `signIn` command it prints (`rawrrr-cli login --integrate`; the user approves in
  the browser), then step 1 again. If the user only wants the code removed, skip sign-in and the
  rawrrr-side steps.
- `membership` in `gaps`: the project belongs to a workspace this account isn't in. You can remove
  the code and the repo config; hiding and the loop need a member: give the dashboard link and
  suggest asking that workspace's admin.
- Nothing anywhere (no project, no snippet, no calls, wake-up `none`, no daemon, no workflow, no
  settings entries, signed out): say "nothing left to remove" and stop.

Show what you found as one short block:

```
rawrrr on app.acme.com (prj_…, workspace Acme, https://rawrrr.io)
  widget:   visible; snippet in 2 files, 34 calls in 12 files
  loop:     wake-up routine (target …/routines/…/fire, token set …a1b2); this project in triage;
            2 other projects in the workspace use the loop
  machine:  daemon not installed
  repo:     .github/workflows/rawrrr-loop.yml present; .claude/settings.json enables rawrrr
  sign-in:  token "laptop" (loop, projects)
```

## 2. Choose (one wizard call)

Unless the argument already chose, ask in **one** `AskUserQuestion` call, leaving out a question
whose answer step 1 already settled:

1. **The widget** (header "Widget"):
   - **Hide the tiger (Recommended)**: visitors stop seeing it right away, on every site, with no
     code change and no deploy. The snippet and log calls stay in the code and cost nothing while
     hidden. "Integrate rawrrr" shows it again in one step. (If `project.widget.visible` is
     already `hidden`, say so and offer only **Remove fully** and **Leave it hidden**.)
   - **Remove fully**: the snippet, every `Rawrrr.log`, `setContext`, `setUser` and `setLanguage`
     call, the helper and its types, `data-rawrrr` attributes, the CSP entries and widget-only
     build settings. Its `preview` lists the files and counts ("34 log calls in 12 files").
2. **The loop** (header "Loop"), when a wake-up mode is set or this project's loop is on:
   - If other projects in the workspace still use the loop: **Turn it off for this project only
     (Recommended)**, **Stop the loop for the whole workspace**, **Leave the loop as it is**.
   - Otherwise: **Stop the loop (Recommended)**, **Leave the loop as it is**.
3. **Repo config** (header "Repo config"), when `.claude/settings.json` has the plugin entries:
   **Keep the plugin entries (Recommended)** (teammates may still use the plugin) or **Remove
   them**, with the edit as the `preview`.
4. **Sign out** (header "Sign out"), when signed in: **Sign out and revoke the token
   (Recommended)** or **Stay signed in**.

Only if a privacy page mentions the widget, ask one more call (header "Privacy page"): **Keep the
paragraph until old reports are handled (Recommended)** or **Remove the paragraph**, with the
proposed edit as the `preview`.

## 3. Stop the loop

Skip with "loop left as it is" if the user chose that.

**This project only:** set its loop mode to off. With an `--integrate` sign-in:

```sh
rawrrr-cli project update <id> --settings '{"loop":{"mode":"off"}}'
```

Without one, give the link: `<server>/app/p/<id>`, AI loop tab, mode **Off**. Leave the
workspace's wake-up alone; say the other projects keep using it.

**Whole workspace:** first take down what the wake-up mode from `loop show` points at, then set
the mode to none. If the mode is already `none`, nothing is installed and nothing is stored, say
"loop already stopped".

- **`routine`**: you can't delete it from here. Tell the user: open
  **claude.ai/code/routines**, open the routine whose API trigger matches the target (`…/routines/<id>/fire`;
  show the id, it is not a secret), and delete it there (or remove its API trigger). Its
  environment holds `RAWRRR_TOKEN` (and maybe `GH_TOKEN`); deleting the routine deletes those.
- **`action`**: the target is `<owner/name>`. If `.github/workflows/rawrrr-loop.yml` exists, ask
  **Open a PR removing .github/workflows/rawrrr-loop.yml?** (`Open the PR (Recommended)`, `Show me
  only`). After a yes: branch, delete only that file, commit and open a PR the way the repo does
  it; say it stops once merged into the default branch. Then name the repo secrets to delete in
  GitHub → Settings → Secrets and variables → Actions (names only, never values):
  `RAWRRR_TOKEN`, and `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` only if nothing else in the
  repo uses Claude. `gh secret delete RAWRRR_TOKEN -R <owner/name>` does it; ask before running it.
  The fine-grained dispatch token the user made for rawrrr can be deleted in GitHub → Settings →
  Developer settings → Personal access tokens.
- **`webhook`**: tell the user to remove their receiver from their service (the route that checks
  `x-rawrrr-signature`) and its `RAWRRR_WEBHOOK_SECRET` the way they deploy; you may remove the
  receiver from this repo if it lives here, after a yes.
- **`daemon`**, or `daemon status` says installed whatever the mode: `rawrrr-cli daemon uninstall`.
  It stops the service and removes its file; logs stay in `~/.rawrrr/`. Then `daemon status` must
  say not installed.
- **`terminal`**: nothing installed; a `rawrrr-cli watch` in an open session stops when that
  session ends (or stop its Monitor).
- An **adopted loop** (`loop discover`: the team's own loop with rawrrr lines in it): offer to
  remove only the rawrrr lines from their prompt or skill; their loop itself stays.

Then:

```sh
rawrrr-cli loop set --mode none
```

Say that when the mode becomes `none`, rawrrr erases the stored routine trigger token, dispatch
token or webhook signing secret, so nothing can be fired with it any more. `rawrrr-cli loop show`
must say `wake-up mode: none` and `secret: not set`. Also turn each project's loop mode off as
above, so the safety-net tick finds nothing to do.

## 4. The widget

### 4a. Hide the tiger

```sh
rawrrr-cli project set <id> --widget hidden
```

That's all. Confirm the result says the tiger is hidden. No commit, no deploy.

### 4b. Remove fully

Search the whole repo (not `node_modules`, build output or lock files). `project find` gives the
counts; you still need every hit:

- the snippet: the stub (`window.Rawrrr=window.Rawrrr||…`) and the script tag (`rawrrr.js` with
  `data-project="prj_…"`), in every shell or layout;
- calls: `Rawrrr.log(`, `Rawrrr.setContext(`, `Rawrrr.setUser(`, `Rawrrr.setLanguage(`, `Rawrrr.timeline(`, `window.Rawrrr`,
  and calls to a typed helper (often `src/lib/rawrrr.ts`, functions like `track()`/`logEvent()`/
  `setRawrrrContext()`; check its imports);
- the helper file and any type declaration for `window.Rawrrr` (`*.d.ts`, `global.d.ts`);
- `data-rawrrr` / `data-rawrrr-*` attributes;
- the CSP: rawrrr's origin (the snippet's `src` host) and the stub's `'sha256-…'` hash in
  `script-src`, `connect-src`, `img-src` (meta tags, server headers, `_headers`, `vercel.json`,
  `netlify.toml`, nginx or framework config);
- env vars or build settings added only for the widget (e.g. `data-app-version` wiring).

Then:

1. Remove the snippet (both lines) from every shell or layout.
2. Remove each `log`, `setContext`, `setUser` and `setLanguage` call. Then the helper file, its type declarations
   and imports, and any variables, props or effects that existed only to feed it. In auth code,
   remove only the `setUser` line, never the sign-in logic; in a language switcher, only the `setLanguage` line.
3. Remove `data-rawrrr` attributes.
4. Remove rawrrr's origin and the stub hash from the CSP; leave every other source as it was.
5. Remove the version wiring and env vars added only for the widget.
6. Apply the agreed privacy and docs edits.
7. Run `rawrrr-cli project find` again: `snippet.present` must be false and every `calls` count 0
   (except text the user chose to keep).

### 4c. Verify (remove only)

Build, lint and run the project's tests with its own scripts; fix what you broke. If the app runs
locally, open it and check the main screens load without console errors and without the tiger.
Ship it the way the project normally ships changes.

## 5. Repo config

Only if the user chose **Remove them**: in `.claude/settings.json`, remove
`extraKnownMarketplaces.rawrrr` and `enabledPlugins["rawrrr@rawrrr"]`, and nothing else. Drop an
object only if it is left empty; delete the file only if it is left `{}`. Commit the way the repo
does. Already gone: say so.

The rawrrr labels (`rawrrr:*`) and the board stay on GitHub. If the user wants them gone, say how,
by hand: labels in the issue repo under Issues → Labels (deleting a label removes it from every
issue), the board under the owner's Projects → the board → Settings → Delete project. Before
that, `rawrrr-cli board unlink <id>` while the project still exists. Don't do it for them.

## 6. Credentials

Only after every step that needs the token. If the user chose **Sign out**:

```sh
rawrrr-cli logout
```

It revokes the stored token on the server and forgets it on this machine. Already signed out: say
so. Then name the tokens that live elsewhere (names only): `RAWRRR_TOKEN` in a routine's
environment, `RAWRRR_TOKEN` as an Actions secret, `$RAWRRR_TOKEN` in a secret manager or another
machine's sign-in. Logout doesn't reach those; a workspace admin revokes any of them on
`<server>/app/w/<workspace>/tokens` (**Tokens**). Revoking stops the loop that uses it at once.

## 7. Delete on rawrrr (optional, last, always confirmed)

Skip with `--keep-project`, or when the user only hid the tiger and wants to show it again later.
Ask **Delete anything on rawrrr?** (header "Delete") with what each removes in its description:

- **Keep everything (Recommended)**: the project, its settings and history stay; "integrate
  rawrrr" brings the tiger back.
- **Delete this project**: `<server>/app/p/<id>`, settings, **Remove project** at the bottom (a
  workspace admin). Its data in rawrrr is purged after 30 days; the GitHub issues stay in the
  team's repos.
- **Delete the workspace** (only when this was its only project and the user wants to leave rawrrr
  entirely): `<server>/app/w/<workspace>`, the **Delete workspace** card on the overview page.
  Owners only. It is refused while a paid subscription still bills: cancel first on
  `<server>/app/w/<workspace>/billing`; the remaining paid time ends at deletion. The workspace's
  records are purged after 30 days; the GitHub issues stay.
- **Delete my account**: `<server>/app/account`, the **Delete my account** card (type the GitHub
  login to confirm). It removes the sign-in and
  every membership; workspaces where the user is the only member go with it. An only owner of a
  workspace with other members must make someone else owner first. The GitHub issues stay.

Give the link and what to press. **Never press it for them**, never call an API that deletes.
Workspace and account deletion revoke their tokens, so do them after step 6 or instead of it.

## 8. Finish

Summarise in plain words, one line per step: what was found and what was done:

- loop: stopped (how: routine deleted by the user, workflow PR, receiver removed, daemon
  uninstalled), mode none and its stored token erased, or off for this project only, or left;
- widget: hidden (show it again with "integrate rawrrr") or removed (files changed, N calls,
  helper, attributes, CSP);
- repo config: plugin entries removed or kept;
- credentials: signed out and revoked, and which tokens elsewhere still need revoking;
- rawrrr: kept, or which delete link was given;
- GitHub issues, labels and the board are unchanged.

What the user still has to do by hand goes last, as a short checklist (delete the routine, merge
the PR, delete the repo secrets, press delete in the dashboard). To remove the plugin itself:
`/plugin uninstall rawrrr`.
