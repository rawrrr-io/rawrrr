---
name: disintegrate
description: Remove rawrrr.io (the tiger feedback button) from this project - the widget snippet, Rawrrr.log()/setContext() instrumentation, the typed helper, data-rawrrr attributes and the CSP entries - and, if the user wants, turn off the AI loop and delete the rawrrr project in the dashboard. Use when the user says "remove rawrrr", "uninstall rawrrr", "disintegrate rawrrr", "take the tiger off the site", "remove the feedback widget", or runs /rawrrr:disintegrate. The opposite of /rawrrr:integrate.
argument-hint: "[--keep-project]"
---

# Disintegrate rawrrr

You undo `/rawrrr:integrate` in the project in this session: the code changes come out cleanly, the
app keeps working exactly as before, and the rawrrr side (project, tickets, board) changes only if
the user says so. Arguments: `$ARGUMENTS` (`--keep-project`: only remove the code).

## Rules

- **Code first, rawrrr second.** Removing the code is safe and reversible (git). Deleting the rawrrr
  project is not: **Ask** before it, and send the user to the dashboard to do it themselves.
- **Never touch GitHub issues, labels or the board.** Tickets already filed stay where they are: they
  are the team's history. Say so in the summary.
- **Leave the app working.** Remove a log call, not the code around it: if a handler did only
  `Rawrrr.log(…)`, remove the handler only when nothing else uses it; keep every other line.
- Commit, push and deploy the way this project already does (its `CLAUDE.md` and routine); this skill
  adds no rule of its own.
- `rawrrr-cli` is on PATH while the plugin is enabled; otherwise use
  `node "${CLAUDE_PLUGIN_ROOT}/bin/rawrrr-cli"`. Add `--json` when you parse output.

## 1. Find everything rawrrr added (read-only)

Search the whole repo (not `node_modules`, build output or lock files) and list each hit by file:

- the snippet: the stub (`window.Rawrrr=window.Rawrrr||{q:[]…`) and the script tag (`rawrrr.js` with
  `data-project="prj_…"`); note the project id;
- instrumentation: `Rawrrr.log(`, `Rawrrr.setContext(`, `Rawrrr.timeline(`, `window.Rawrrr`, and
  calls to the typed helper (often `src/lib/rawrrr.ts`, functions like `track()`/`logEvent()`/
  `setRawrrrContext()`; check its imports);
- the helper file itself and any type declaration for `window.Rawrrr` (`*.d.ts`, `global.d.ts`);
- `data-rawrrr` / `data-rawrrr-*` attributes;
- the CSP: `rawrrr.io`, `rawrrr.zengarden.space` and the stub's `'sha256-…'` hash in `script-src`,
  `connect-src`, `img-src` (meta tags, server headers, `_headers`, `vercel.json`, `netlify.toml`,
  nginx or framework config);
- mentions in docs, privacy pages or the README that describe the widget, and env vars or build
  settings added for it (e.g. `data-app-version` wiring).

If nothing is found, say so and stop.

## 2. Plan (one message)

Send **one** message and wait for the user's OK or changes:

- **Code:** the files and what goes from each (counts are enough for log calls: "34 log calls in
  12 files").
- **rawrrr project** `<name>` (`prj_…`, from `rawrrr-cli project list`), unless `--keep-project`:
  - **Keep it** (default): nothing changes on rawrrr; the widget simply stops loading. Easy to undo.
  - **Turn the AI loop off**: the loop stops working on this project's tickets.
  - **Delete it**: in the dashboard, by a workspace admin. The project, its settings and its AI key
    are removed; GitHub issues stay. Cannot be undone from here.
- **Privacy text:** if a privacy page mentions the widget, propose the edit (removing the paragraph,
  or keeping it until old reports are handled; the user decides).

## 3. Remove the code

1. Remove the snippet (both lines) from every shell or layout.
2. Remove each log and context call. Then remove the helper file, its type declarations and imports,
   and any variables, props or effects that existed only to feed it.
3. Remove `data-rawrrr` attributes.
4. Remove the rawrrr origins and the stub hash from the CSP; leave every other source as it was.
5. Remove the `data-app-version` wiring and env vars added only for the widget.
6. Apply the agreed docs and privacy edits.
7. Search again (step 1): no hits may remain except the user's chosen privacy text.

## 4. Verify

Build, lint and run the project's tests; fix what you broke. If the app runs locally, open it and
check the main screens load without console errors and without the tiger. Ship it the way the project
normally ships changes.

## 5. rawrrr side (only what the user chose)

Both are dashboard-only (agent tokens can't change them). Give the user the link and what to press:

- **Loop off:** `<server>/app/p/<id>?tab=loop`, mode **Off**.
- **Delete:** `<server>/app/p/<id>?tab=settings`, **Remove project** at the bottom (a workspace
  admin). Don't do it for them.

`<server>` is the rawrrr server the CLI uses (`rawrrr-cli doctor` shows it; normally
`https://rawrrr.io`).
- If the AI loop ran on this machine, its local checkout and state are untouched; mention
  `rawrrr-cli doctor` to see them.

## 6. Finish

Summarise: the files changed, what was removed (snippet, N log calls, helper, attributes, CSP), what
happened on rawrrr (kept, loop off, or delete link given), and that GitHub issues, labels and the
board are unchanged. To remove the plugin itself: `/plugin uninstall rawrrr`.
