---
name: integrate
description: Integrate rawrrr.io (the tiger feedback button) into this project end to end - sign in, create the rawrrr project, add the widget snippet, instrument the UI with Rawrrr.log() events, and verify. Use when the user says "integrate rawrrr", "add rawrrr", "add rawrrr feedback", "add the tiger feedback button", "set up the rawrrr widget", "add a feedback widget with rawrrr", runs /rawrrr:integrate, or points at rawrrr.zengarden.space/integrate.md. Safe to run again on an integrated project.
argument-hint: "[site URL]"
---

# Integrate rawrrr

You add the rawrrr feedback widget to the project in this session: a rawrrr project wired to its
GitHub repo, the snippet in the app's shell, and descriptive `Rawrrr.log()` events so every report
carries a readable "Last moments" story. Work through the steps in order. Arguments: `$ARGUMENTS`
(optional: the site URL).

## Rules

- **Never ask for, read, print or store the Anthropic API key.** Not in chat, files, env or
  commands you run. If the user pastes one anyway: don't repeat or use it; tell them to revoke it in
  the Anthropic Console and use step 5.
- **Ask once** to confirm the project plan (step 4). Everything else that needs the user is marked
  **Ask**; don't ask more than that.
- **Commit, push and deploy the way this project already does.** Follow its `CLAUDE.md`,
  contributing rules and the routine the user normally uses; this skill adds no rule of its own about
  committing or deploying, and doesn't override the project's. If the project has no routine, do
  what you would for any other change in it.
- **Ask** before a test report: it files a real GitHub issue.
- Follow the repo's `CLAUDE.md`, code style and linters. Add no dependency. Change only the shell or
  layout, an optional helper (`instrument.md`), log calls, `data-rawrrr` attributes and the CSP.
- `fb` is on PATH while the plugin is enabled; otherwise use `node "${CLAUDE_PLUGIN_ROOT}/bin/fb"`.
  Add `--json` when you parse output. Exit 2 is an error: read the message, don't retry blindly. A
  403 that mentions the projects scope means step 2.
- `fb login` and `fb project check --wait` block while they wait. Run them with a 10-minute Bash
  timeout.

## 1. Look at the project (read-only)

Note down:

- the stack, framework and build tool (`package.json`, framework config, `book.toml`,
  `hugo.toml`/`config.toml`, `_config.yml`, …);
- the HTML shell or root layout that every page uses ([frameworks.md](frameworks.md));
- the routes and main screens, and the main user actions on each (for step 7);
- where it is deployed: production URLs and any path prefix (look at `CNAME`, `base`/`basePath`/
  `site_url`/`baseURL`, deploy workflows, the README). GitHub Pages project sites are
  `https://<owner>.github.io/<repo>/`; the prefix is `/<repo>/`;
- the local dev command and URL, if the app runs locally;
- a build-time version (package version, a `VITE_`/`NEXT_PUBLIC_` env, a git tag), if any;
- the repo: `git remote get-url origin`, and `gh repo view <owner/name> --json visibility`;
- an existing integration: search for `rawrrr.js` and `data-project="prj_`. If found, this is a
  re-run (see the end).

## 2. Sign in

If `fb repos --json` already succeeds, skip this step. Otherwise run `fb login --integrate` from the
project root. It prints a URL and a code and opens the browser. Tell the user:

> Approve rawrrr access in the browser (code `XXXX-XXXX`). If you have no rawrrr workspace yet, the
> page lets you create one. Only a workspace owner can approve project access.

Exit 1 means denied or expired: **Ask** whether to try again.

## 3. Bot

Run `fb repos --repo <owner/name>` for the issue repo (and the fallback repo, if one is planned).
Exit 0: covered. Exit 1: give the user the printed install link ("Install the rawrrr bot on
`<owner/name>`, then tell me"), wait for their reply, and run it again. "You are not an admin"
means someone with admin rights on the repo must do this.

## 4. Project

Run `fb project list --json`. If a project already uses this issue repo and site, reuse its `id` and
go to step 5. Otherwise send **one** message with the plan and wait for the user's OK or changes:

- **Name:** the product's name.
- **Sites:** each production origin with its path prefix, plus the local dev URL (e.g.
  `http://localhost:5173`) if you will verify locally in step 8. The widget only runs on these.
- **Issue repo:** `owner/name`, and what its visibility means:
  - public: reports become public GitHub issues, but only after the reporter previews the text and
    consents; screenshots and the activity log stay private attachments;
  - private: everything stays in the repo, visible to its collaborators.
- **Fallback repo** (public issue repo only, optional): a private repo behind "Send privately
  instead".
- **Code repo:** only if the code lives in another repo than the issues.

Then:

```sh
fb project create --name "<name>" --site <url> [--site <url>…] --issue-repo <owner/name> \
  [--fallback-repo <owner/name>] [--code-repo <owner/name>]
```

A site is a URL with an optional path prefix: `https://me.github.io/my-book/`. Creating again with
the same repo and site returns the same project. Note the `id` (`prj_…`) and the dashboard links it
prints. `limit_reached` means the plan's project limit: tell the user and stop.

## 5. AI key

Explain in one or two sentences: the AI helpers help reporters write clear reports; they run on the
project's own Anthropic key, and the widget works without them. Offer three ways, and continue with
step 6 while the user decides:

1. **Dashboard:** paste it at the "AI key" link from step 4 (`<server>/app/p/<id>?tab=key`).
2. **Secret manager:** the user runs, in their own terminal or with `!` in this session, e.g.
   `op read "op://<vault>/<item>/credential" | fb key set <id>`. It prints only the last four
   characters.
3. **Skip** for now.

Suggest a dedicated key named `rawrrr-<project>` with a monthly spend limit set in the Anthropic
Console. Check later with `fb project check <id>` (item `key`); never look at the key itself.

## 6. Snippet

Run `fb project snippet <id>` and insert the two lines **verbatim** into the shell that every page
uses, as [frameworks.md](frameworks.md) says for this stack: the stub first in `<head>`, before the
app's scripts. Add `data-app-version="…"` to the script tag, wired to the build's version, where the
stack can template it. Exactly once per page. If the site sends a Content-Security-Policy, update it
([frameworks.md](frameworks.md), CSP).

## 7. Instrument

Follow [instrument.md](instrument.md): add `Rawrrr.log()` at the moments that explain what the user
was doing, across all main screens: route and screen changes in the app's words; dialogs, menus,
panels and tabs; the start and the end of every meaningful action, including failures with a short
reason; empty states, validation errors, retries, offline and slow states. Put app state in
`setContext()`. Add `data-rawrrr` names to important controls without a clear label. Guard every
call; never log typed text, personal data or tokens.

## 8. Verify

1. Build, lint and run the project's tests. Fix what you broke.
2. If the app runs locally (and its local URL is a site): start it, click through the main screens
   and actions, then read `Rawrrr.timeline()` in the page (browser tools if you have them;
   otherwise ask the user to run `copy(Rawrrr.timeline())` in the devtools console and paste it).
   Check it against the self-check in [instrument.md](instrument.md) and fix the gaps.
3. Ship it the way the project normally ships changes (commit, push, deploy, or hand over to the
   user, as its rules and routine say). The widget check below needs the deployed site.
4. `fb project check <id> --wait --timeout 540`. It waits until the widget has pinged from every
   site. On a timeout, check the snippet in the deployed HTML, the site list and the CSP, and show
   the user the checklist.
5. **Ask** before a test report: it files a real GitHub issue. If yes, the user (or you, in the
   browser) opens the tiger, sends "Test report from the rawrrr integration", and
   `fb project check <id>` shows `first_ticket`.

## 9. Finish

- Offer the AI loop (it is `off` by default): the `rawrrr:feedback-loop` skill triages and answers
  reports from Claude Code. Setup: `fb doctor`, then the mode in the dashboard.
- Summarise: the project id and dashboard link, the sites, the files you changed, the events you
  added per screen, what is still open (key, deploy, widget ping, test report).

## Running it again

On an integrated project: reuse the project (step 4 finds it), keep the snippet (fix it only if it
differs from `fb project snippet`), add a site with `fb project update <id> --site …` (pass all
sites; it replaces the list), and add instrumentation only where screens or actions lack it. Don't
duplicate events that already exist.
