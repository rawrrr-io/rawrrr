---
name: integrate
description: Integrate rawrrr.io (the tiger feedback button) into this project end to end - find out whether it is already integrated, sign in, create or reuse the rawrrr project, choose who sees the tiger, choose a GitHub Projects board (existing, new or none), add the widget snippet, wire sign-in with Rawrrr.setUser, instrument the UI with Rawrrr.log() events, and verify. Also shows a hidden tiger again and fills gaps. Use when the user says "integrate rawrrr", "add rawrrr", "add rawrrr feedback", "add the tiger feedback button", "set up the rawrrr widget", "show the tiger again", "add a feedback widget with rawrrr", runs /rawrrr:integrate, or points at rawrrr.io/integrate.md. Safe to run again: it changes nothing when everything is already in place.
argument-hint: "[site URL]"
---

# Integrate rawrrr

You add the rawrrr feedback widget to the project in this session: a rawrrr project wired to its
GitHub repo, the snippet in the app's shell, and descriptive `Rawrrr.log()` events so every report
carries a readable "Last moments" story. Arguments: `$ARGUMENTS` (optional: the site URL).

**Always start with step 0.** It tells you whether this is a new integration, a hidden tiger, a
finished one or a half-finished one, and which steps to run. Running this skill again on a finished
integration must change nothing.

## Rules

- **Never ask for, read, print or store the Anthropic API key.** Not in chat, files, env or
  commands you run. If the user pastes one anyway: don't repeat or use it; tell them to revoke it in
  the Anthropic Console and use step 6.
- **Questions are a wizard** (SPEC §11.3). Every point marked **Ask** is an `AskUserQuestion` call,
  never a free-text question: 2–4 options, the recommended one first with "(Recommended)" at the
  end of its label, each question saying what you found so it stands on its own (e.g. "This repo
  is public and the app has its own sign-in. Who should see the tiger?"), related questions
  together in one call (up to 4), and a `preview` on the options when the user compares concrete
  things (the plan, a snippet diff, board lanes). "Other" is always offered by the tool; don't add
  it. The plan, the audience and the board are **one** call (step 4); everything else that needs
  the user is marked **Ask**; don't ask more than that.
- **Unattended runs ask nothing.** In `claude -p` or any run without a user, don't ask: use what
  `project find` and earlier choices already settle, skip what needs a decision, and stop with a
  list of what the user must decide.
- **Check before you act, every step.** Never create a second project, a second snippet, a second
  `setUser` or `setLanguage` call, or a second log call for the same moment. Update in place instead.
- **Commit, push and deploy the way this project already does.** Follow its `CLAUDE.md`,
  contributing rules and the routine the user normally uses; this skill adds no rule of its own about
  committing or deploying, and doesn't override the project's.
- **Ask** before a test report: it files a real GitHub issue.
- Follow the repo's `CLAUDE.md`, code style and linters. Add no dependency. Change only the shell or
  layout, an optional helper ([instrument.md](instrument.md)), log calls, `setUser` and `setLanguage` calls in the
  sign-in and language-switch code, `data-rawrrr` attributes and the CSP.
- Edit files with your own file tools (Read, Edit, Write), not with `sed`, `echo >>` or other shell
  tricks: they differ between macOS, Linux and Windows.
- `rawrrr-cli` is on PATH while the plugin is enabled; otherwise use `node "${CLAUDE_PLUGIN_ROOT}/bin/rawrrr-cli"`.
  Add `--json` when you parse output (`project find` always prints JSON). Exit 2 is an error: read the
  message, don't retry blindly. A 403 that mentions the projects scope means step 2.
- `rawrrr-cli login` and `rawrrr-cli project check --wait` block while they wait. Run them with a
  10-minute Bash timeout.
- **One login per server, chosen per repo.** `rawrrr-cli login` is idempotent: it reuses a working
  token with the needed scopes and makes a new one only when that is missing (a replaced token is
  revoked). Run it from the repo root; the repo then remembers its server. Never set
  `RAWRRR_CONFIG_DIR` per project, never copy a token out of the credentials file, and don't retry a
  login to "fix" a 401: run `rawrrr-cli whoami`, which says which server was asked, why, and whether
  the token works there. A token kept in a secret manager as `$RAWRRR_TOKEN` goes to
  `https://rawrrr.io` unless `$RAWRRR_SERVER` is set beside it (map both, e.g. in `.sealctl.toml`).
- `gh` is optional. Without it, skip what needs it and give the user the dashboard link instead.

## 0. Find the state

From the project root, run:

```sh
rawrrr-cli project find [--repo <owner/name>] [--site <url>…]
```

It searches the code for the snippet and for `Rawrrr.` calls (respecting `.gitignore`, skipping
dependencies and build output) and, when you are signed in, asks rawrrr which project this repo,
site or snippet already has. It takes the repo from `git remote` when `--repo` is missing. Pass the
production URLs you know with `--site`. The JSON has:

- `state`: `new`, `hidden`, `visible`, `partial`, or `null` (not signed in yet);
- `summary`: one plain sentence; `gaps`: what is missing or worth offering;
- `project`: the project this code is wired to (id, name, sites, `widget.visible`,
  `widget.audience`, `lastPingAt`, `board`, `key`), and `snippet`, `calls` (counts of `log`,
  `setContext`, `setUser`, `setUserNull`, `setLanguage`, `dataRawrrr`);
- `signIn`: the exact login command when you need one (it names the snippet's server, so a staging
  integration stays on staging).

**Say what you found in one line before doing anything** (use `summary`), then:

| State | What to do |
|---|---|
| `null` | Run `signIn` (step 2), then run `project find` again. Don't decide anything before that. |
| `new` | The full run: steps 1 to 10. |
| `hidden` | The snippet and project exist; the tiger is switched off. **Ask** one question: **Show the tiger** (Recommended; `rawrrr-cli project set <id> --widget visible`; nothing else changes, no deploy needed), or **Show it and fill the gaps** (the same, then the steps for each gap below; name the gaps in the option's description). Done after that. |
| `visible` | Already integrated. If `gaps` holds only `board`, `key` or nothing, say "rawrrr is already integrated" and **Ask** one `multiSelect` question listing only what is open: fill instrumentation gaps (step 8), change the audience (step 4, audience only), link a board (step 5), add the AI key (step 6) (at most 4 options; "Other" lets the user say "nothing"). If the user wants none, stop without changing anything. |
| `partial` | Explain in plain words what is missing (from `summary` and `gaps`) and continue from the step that fixes it. |

Each gap maps to a step:

| Gap | Fix |
|---|---|
| `sign-in` | Step 2 (with `signIn`), then `project find` again |
| `membership` | The snippet's project belongs to a workspace this account isn't in. Say so, give the dashboard link (`<server>/app`) and ask the user to request an invite from that workspace's admin. **Never create a second workspace or project.** Code-only work that needs no rawrrr access (instrumentation gaps, step 8) may still run. |
| `server-mismatch` | The snippet names another rawrrr server (production vs staging). Sign in to that server: run `signIn`. |
| `project` | The snippet names a project rawrrr doesn't know (deleted, or another account). **Ask**: **Create a new project and update the snippet's id** (Recommended; steps 4 and 7, in place) or **Stop, I'll check the old project first**. |
| `snippet` | A project exists but the code has no snippet: reuse that project; steps 7 to 9. |
| `stub` | The script tag is there but the stub line is missing: add it (step 7). |
| `stub-outdated` | The stub predates a method (`setLanguage`…): replace that line with the stub from `rawrrr-cli project snippet <id>` in place (the script tag stays), and recompute the CSP hash if the app pins one (frameworks.md). Calls to the missing method before the widget loads are lost until then. |
| `widget-hidden` | The `hidden` row above. |
| `set-user`, `set-user-signout` | Step 7b. |
| `instrumentation` | Step 8. |
| `no-ping` | Step 9 (ship it, then `project check --wait`). |
| `board`, `key` | Offers only: steps 5 and 6. Never a reason to call the integration unfinished. |

On a re-run, skip every step whose check passes. When nothing is missing, change nothing: no new
commit, no reformatting, no "refreshing" the snippet.

## 1. Look at the project (read-only)

Note down:

- the stack, framework and build tool (`package.json`, framework config, `book.toml`,
  `hugo.toml`/`config.toml`, `_config.yml`, …), and the package manager (lock file: `package-lock.json`
  npm, `pnpm-lock.yaml` pnpm, `yarn.lock` yarn, `bun.lock` bun) so you run its own scripts;
- **monorepos** (`workspaces`, `pnpm-workspace.yaml`, `turbo.json`, `nx.json`, `apps/*`): which
  apps are web apps users visit. Each app shell gets the snippet of the one project; a second app is
  offered as its own project only if the user wants that;
- the HTML shell or root layout that every page uses ([frameworks.md](frameworks.md));
- the routes and main screens, and the main user actions on each (for step 8);
- where it is deployed: production URLs and any path prefix (look at `CNAME`, `base`/`basePath`/
  `site_url`/`baseURL`, deploy workflows, the README). GitHub Pages project sites are
  `https://<owner>.github.io/<repo>/`; the prefix is `/<repo>/`;
- the local dev command and URL, if the app runs locally;
- a build-time version (package version, a `VITE_`/`NEXT_PUBLIC_` env, a git tag), if any;
- the repo: `git remote get-url origin`; public or private (`gh repo view <owner/name> --json visibility`,
  or ask the user without `gh`);
- **whether the app has its own sign-in**, and where the signed-in user becomes known and where they
  sign out (auth provider, session hook, store, `onAuthStateChanged`, `useSession`, `/api/me`,
  server templates with `current_user`). You need this for the audience (step 4) and `setUser` (7b).
- **its languages** (for the app language and the AI translator, step 4 and 7c): an i18n library or
  language switcher (`i18next`/`react-i18next`, `react-intl`/FormatJS, `next-intl`, Next.js `i18n`
  routing, `vue-i18n`, `svelte-i18n`, `@angular/localize`, `ngx-translate`, Rails `I18n`, Django
  `gettext`, Hugo/Jekyll multilingual sites…), its locale files (which languages exist), and the
  handler that runs when the language changes. Check whether that handler (or the framework) keeps
  `<html lang>` up to date: `document.documentElement.lang = …`, `<html lang={locale}>` in the root
  layout, `i18n.on("languageChanged", …)`. Without a switcher, note the one language the UI is
  written in (its copy, not a boilerplate `<html lang="en">`).

## 2. Sign in

Skip if `project find` said `signedIn: true`. Otherwise run the `signIn` command it printed
(normally `rawrrr-cli login --integrate`) from the project root. It prints a URL and a code and
tries to open the browser. Tell the user:

> Approve rawrrr access in the browser: open the link and enter the code `XXXX-XXXX`. Any browser
> works, also on another device. If you have no rawrrr workspace yet, the page lets you create one.

In a remote, cloud or container session the browser won't open by itself: give the user the URL and
code to open on their own machine. Exit 1 means denied or expired: **Ask** **Try again**
(Recommended) or **Stop for now**.
Then run `project find` again and go by its state.

## 3. Bot

Run `rawrrr-cli repos --repo <owner/name>` for the issue repo (and the fallback repo, if one is planned).
Exit 0: covered, go on. Exit 1: give the user the printed install link ("Install the rawrrr bot on
`<owner/name>`, then tell me"), wait for their reply, and run it again. "You are not an admin"
means someone with admin rights on the repo must do this.

## 4. Plan, audience and board (one wizard call)

If `project find` returned a `project`, reuse its `id` and skip creating one (only offer changes
the user asked for, with `rawrrr-cli project update`); run `rawrrr-cli board list <id> --json` now
so the board question can name the real boards, and leave out the questions whose answer is
already in place (audience matches, a board is linked).

Without a project, look up candidate boards read-only first, so the board question can name them:
`gh project list --owner <owner> --format json --limit 20` (skip without `gh` or the `project`
scope; then the board question offers only "create" and "no board").

**Ask** in **one** `AskUserQuestion` call, up to these four questions:

1. **The plan** (header "Plan"). The question names what you found ("Create a rawrrr project for
   acme/app on https://app.acme.com?"). The first option, **Create it as planned (Recommended)**,
   carries the whole plan as its `preview`:
   - **Name:** the product's name.
   - **Sites:** each production origin with its path prefix, plus the local dev URL (e.g.
     `http://localhost:5173`) if you will verify locally in step 9. The widget only runs on these.
   - **Issue repo:** `owner/name`, and what its visibility means:
     - public: reports become public GitHub issues, but only after the reporter previews the text
       and consents; screenshots and the activity log stay private attachments;
     - private: everything stays in the repo, visible to its collaborators.
   - **Fallback repo** (public issue repo only, optional): a private repo behind "Send privately
     instead".
   - **Code repo:** only if the code lives in another repo than the issues.
   - **Ticket language:** what the team reads and writes on GitHub (issue summaries, the loop's
     notes and replies). Default English; propose the language the team writes in if it isn't
     English.
   - **App language:** `auto` (follow the page) when the app has a language switcher (step 1); a
     fixed code when it has none (question 4 below).

   Other options: **Change something** (the user says what in "Other" or a follow-up), and, when
   the repo is public, **Use a private fallback repo too**.
2. **Who sees the tiger** (header "Audience"), recommended first: **Signed-in users only**
   (Recommended when step 1 found a sign-in: fewer strangers, and a stable identity that helps
   rawrrr's spam protection; you add one line after sign-in and one after sign-out, 7b), **Everyone**
   who visits the site (Recommended when the app has no sign-in), **Only your team** (rawrrr
   members, through a member link: a private beta or internal tool).
3. **Board** (header "Board"): where the team steers the queue: a GitHub Projects board (drag a card
   to **Ready** to approve it), or no board (status lives in `rawrrr:*` labels; works fine, and a
   board can be added later). Options, recommended first, at most 4:
   - **Use "<board>"** (for each existing board worth offering, at most two): its `preview` shows
     the board's lanes now and what linking adds (lanes such as Inbox, Needs decision, Ready, and
     fields such as Priority, Site, Decider). rawrrr renames and removes nothing, and the team's
     cards keep their lanes.
   - **Create a new board** "<name> feedback" in `<owner>`, linked to the repo; `preview`: rawrrr's
     lanes Inbox → Triage → Needs decision → Waiting for reporter → Ready → In progress → In review
     → Done / Declined.
   - **No board for now**: labels carry the status.

   Recommend: the board the repo already uses; otherwise a new board when the team wants to approve
   work by dragging cards or plans to run the AI loop, else no board. Never choose for the user.
   Skip this question when a board is already linked (`board list` says `keep`).
4. **Languages** (header "Language"), only when step 1 found something to decide:
   - **No language switcher:** "What language is your app in?": the language its UI copy is
     written in first, marked (Recommended), then the ticket language if different, then one more
     likely one. The answer becomes a fixed app language (`--app-language <code>`); the page's
     `<html lang>` is then ignored.
   - **The app's language(s) differ from the ticket language** (a switcher with other languages, or
     a fixed app language that isn't the ticket language): offer the **AI translator** instead, or
     as a second question in the same call (header "Translator"): **Turn on the AI translator
     (Recommended)**: reporters' words arrive on GitHub translated into the ticket language with
     their original kept below, and your team's replies show in the reporter's language in the
     widget, marked as AI translations; it runs on the project's own Anthropic key (step 6) and
     counts against its daily AI budget. **Keep one language**: no translation; reporters may see
     replies in the ticket language. With no key yet, say that the translator starts working once
     one is set.

   Keep it to at most 4 questions in the call; drop this one when everything is already decided
   (`project.settings` matches).

Then, only if there is no project yet:

```sh
rawrrr-cli project create --name "<name>" --site <url> [--site <url>…] --issue-repo <owner/name> \
  [--fallback-repo <owner/name>] [--code-repo <owner/name>] \
  [--ticket-language <code>] [--app-language auto|<code>] [--translator on|off]
```

For an existing project, change only what the user chose: `rawrrr-cli project update <id>
--ticket-language <code> --app-language auto|<code> --translator on|off`. (`--language` is the old
name of `--ticket-language`.)

Creating again with the same repo and first site returns the same project, so a retry is safe. Note
the `id` (`prj_…`) and the dashboard links. `limit_reached` means the plan's project limit: tell the
user and stop. Then set the audience (skip if `project.widget.audience` already matches):

```sh
rawrrr-cli project set <id> --audience everyone|signed-in|members
```

With `signed-in`, step 7 also wires `Rawrrr.setUser({ id })` after sign-in and `setUser(null)` after
sign-out (7b).

## 5. Board

Carry out the board answer from step 4. Skip when `project.board` is true and the user didn't ask
to change it.

Run `rawrrr-cli board list <id> --json` (now that the project exists). It lists the open boards
linked to the repo and owned by the repo's owner, each with its lanes, card count and what linking
would add, plus a recommendation. If it shows the chosen board, link it; if the answer no longer
fits what it found (the board isn't reachable, or there are boards the first question couldn't
name), **Ask** once more with the options from `board list`, the same way.

Then run the choice: `rawrrr-cli board link <id> <board-url>`, `rawrrr-cli board create <id>
[--title "<title>"]`, or nothing.

- **No `gh`** (or it isn't signed in): don't install it for the user. Offer "no board for now" or
  linking a board later in the dashboard (`<server>/app/p/<id>`).
- An error that says `gh auth refresh -s project`: ask the user to run `! gh auth refresh -s project`
  (it opens the browser), then run the command again.
- A link error that the bot can't reach the board: the rawrrr bot reaches boards owned by an
  organisation it is installed on; a board on a personal account may not work. **Ask**: **No board
  for now** (Recommended) or **A new board in the organisation**.

## 6. AI key

Skip when `project.key` is true. **Ask** one question that explains in a sentence what it is for
("The AI helpers help reporters write clear reports; they run on the project's own Anthropic key,
and the widget works without them. How do you want to add the key?"), and continue with step 7
whatever the answer:

1. **In the dashboard (Recommended):** paste it at `<server>/app/p/<id>?tab=key`.
2. **From my secret manager:** the user runs, in their own terminal or with `!` in this session,
   e.g. `op read "op://<vault>/<item>/credential" | rawrrr-cli key set <id>`. It prints only the
   last four characters.
3. **Skip for now.**

Never look at the key itself; `rawrrr-cli project check <id>` (item `key`) says whether one is set.

## 7. Snippet

Run `rawrrr-cli project snippet <id>`. Then, for each app shell (one per web app; see step 1):

- **Already there with the same id and server:** leave it exactly as it is.
- **There with another id or server** (e.g. a teammate's old project, or staging vs production):
  **Ask** **Update it in place** (Recommended) or **Leave it**, with the snippet diff (old and new
  lines) as the `preview`; then replace only the `data-project` value and the `src` host. Never add
  a second copy.
- **Not there:** insert the two lines **verbatim** into the shell every page uses, as
  [frameworks.md](frameworks.md) says for this stack: the stub first in `<head>`, before the app's
  scripts. Add `data-app-version="…"` wired to the build's version where the stack can template it.

Exactly once per page. If the site sends a Content-Security-Policy, add rawrrr's origin once
([frameworks.md](frameworks.md), CSP); don't add an entry that is already there.

### 7b. Sign-in and sign-out (`setUser`)

Needed when the audience is `signed-in`, and useful whenever the app has its own sign-in (it gives
the spam protection a stable identity). Skip when `calls.setUser` > 0 and `calls.setUserNull` > 0,
unless a new sign-in path appeared.

Find the one place where the app learns who is signed in and the one place where it forgets them
(an auth state listener is best: it covers sign-in, sign-out, session restore and token expiry).
Add the calls there, in the app's own code:

```js
// after sign-in, and when a saved session is restored on page load
window.Rawrrr?.setUser?.({ id: String(user.id) });
// after sign-out
window.Rawrrr?.setUser?.(null);
// or one call in an auth listener
window.Rawrrr?.setUser?.(user ? { id: String(user.id), name: user.displayName, email: user.email } : null);
```

- Use the app's own stable, opaque user id (database id, auth provider's `uid`/`sub`) as `id`. Never an
  email, name or phone number there. Only a hash of it ever leaves the page.
- Pass `name`, `email` and `login` whenever the app shows them anywhere (account menu, greeting,
  avatar title). They are never sent: the widget only removes them from what it records, so an
  account button reading "Ann ▾" doesn't put Ann's name in the ticket.
- Mark account menus, profile pages and other areas that show personal data with `data-private`
  (shown in the diff): the recorder then describes clicks there by tag only, and the screenshot
  blacks them out.
- One call per moment: don't add it to every page or component; don't duplicate an existing call.
- Server-rendered apps without client auth code: put it in the base layout, inside the
  signed-in / signed-out branches the template already has (`{% if user %}…{% endif %}`).
- Examples per auth library: [frameworks.md](frameworks.md), "Sign-in".

### 7c. Language switcher (`setLanguage`)

Only with app language `auto` and a language switcher that does **not** keep `<html lang>` up to
date (step 1). The widget follows `Rawrrr.setLanguage()` first, then `<html lang>` (watched live),
then the browser's language. Skip when `calls.setLanguage` > 0, or when the switcher already sets
`<html lang>`.

**Ask** **Add the call (Recommended)** or **Skip**, with the diff as the `preview`, then add one
guarded call in the handler that runs when the language changes, and once at start-up with the
initial language:

```js
// i18next
i18n.on("languageChanged", (lng) => window.Rawrrr?.setLanguage?.(lng));
// any switcher: where the app's locale changes
window.Rawrrr?.setLanguage?.(locale);
```

- Pass the app's own BCP 47 code (`de`, `pt-BR`); `null` hands back to `<html lang>`.
- One call per moment; no call per render. Examples: [frameworks.md](frameworks.md), "Language".

## 8. Instrument

Follow [instrument.md](instrument.md): add `Rawrrr.log()` at the moments that explain what the user
was doing, across all main screens: route and screen changes in the app's words; dialogs, menus,
panels and tabs; the start and the end of every meaningful action, including failures with a short
reason; empty states, validation errors, retries, offline and slow states. Put app state in
`setContext()`. Add `data-rawrrr` names to important controls without a clear label. Guard every
call; never log typed text, personal data or tokens. On a re-run, add events only where a screen
or action has none; never a second event for the same moment.

## 9. Verify

1. Build, lint and run the project's tests with its own package manager and scripts. Fix what you
   broke.
2. If the app runs locally (and its local URL is a site): start it, click through the main screens
   and actions, then read `Rawrrr.timeline()` in the page (browser tools if you have them;
   otherwise ask the user to run `copy(Rawrrr.timeline())` in the devtools console and paste it).
   Check it against the self-check in [instrument.md](instrument.md) and fix the gaps. With the
   `signed-in` audience, sign in first: the tiger appears only then.
3. Ship it the way the project normally ships changes (commit, push, deploy, or hand over to the
   user, as its rules and routine say). The widget check below needs the deployed site.
4. `rawrrr-cli project check <id> --wait --timeout 540`. It waits until the widget has pinged from every
   site. On a timeout, check the snippet in the deployed HTML, the site list and the CSP, and show
   the user the checklist. If the app can't run locally and isn't deployed yet, stop here and tell
   the user to run `rawrrr-cli project check <id>` after their next deploy.
5. **Ask** before a test report, saying it files a real GitHub issue in `<issue repo>`: **Send a
   test report** (Recommended) or **Skip**. If yes, the user (or you, in the browser) opens the
   tiger, sends "Test report from the rawrrr integration", and `rawrrr-cli project check <id>`
   shows `first_ticket`.

## 10. Finish

- Run `rawrrr-cli project find` once more: the state should be `visible` with no gaps other than
  offers you made.
- **Ask** about the AI loop (it is `off` by default; the `rawrrr:iterate-ai-loop` skill triages and
  answers reports from Claude Code): **Not now** (Recommended for a first integration) or **Set up
  the loop** (runs `/rawrrr:loop-setup`, which asks how the loop wakes up).
- Summarise in plain words: the project and its dashboard link, the sites, who sees the tiger, the
  board (or labels), the files you changed, the events you added per screen, and what is still open
  (key, deploy, widget ping, test report). Mention that "disintegrate rawrrr" hides the tiger or
  removes it again.

## Many developers, many setups

- **A teammate runs it later:** step 0 finds the project from the snippet in the code, so they reuse
  it. Not a member of its workspace yet: the `membership` gap; never a second project.
- **Any OS and shell:** macOS, Linux, Windows (PowerShell or Git Bash). `rawrrr-cli` is plain Node.
  Quote paths with spaces; use your file tools for edits.
- **Any Claude Code surface** (terminal, desktop, IDE, web): sign-in is a code you approve in any
  browser.
- **No local run, no `gh`, no tests:** skip what can't run, say so in the summary, and rely on
  `rawrrr-cli project check` after the user deploys.
