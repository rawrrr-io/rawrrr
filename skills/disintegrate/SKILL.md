---
name: disintegrate
description: Hide or remove rawrrr.io (the tiger feedback button) in this project. Offers two ways - hide the tiger (one switch, no code change, no deploy; integrate shows it again) or remove fully (the snippet, Rawrrr.log/setContext/setUser/setLanguage calls, the helper, data-rawrrr attributes and CSP entries) - and, if the user wants, turn off the AI loop or delete the rawrrr project in the dashboard. Use when the user says "remove rawrrr", "uninstall rawrrr", "disintegrate rawrrr", "hide the tiger", "turn off the feedback button", "take the tiger off the site", "remove the feedback widget", or runs /rawrrr:disintegrate. The opposite of /rawrrr:integrate. Safe to run again.
argument-hint: "[hide|remove] [--keep-project]"
---

# Disintegrate rawrrr

You hide or undo `/rawrrr:integrate` in the project in this session. Hiding is one switch on
rawrrr's side; removing takes the code out cleanly so the app keeps working exactly as before.
GitHub issues, labels and the board are never touched. Arguments: `$ARGUMENTS` (`hide` or `remove`
to skip the question; `--keep-project`: never offer deleting the project).

## Rules

- **Hiding first.** It is the default: instant, no code change, no deploy, fully reversible.
- **Never delete the rawrrr project yourself.** Deleting it is in the dashboard, by a workspace
  admin; you give the link.
- **Never touch GitHub issues, labels or the board.** Tickets already filed stay: they are the
  team's history. Say so in the summary.
- **Leave the app working.** Remove a rawrrr call, not the code around it: if a handler did only
  `Rawrrr.log(…)`, remove the handler only when nothing else uses it; keep every other line.
- **Idempotent.** Hiding a hidden tiger, or removing code that is already gone, changes nothing;
  say "already hidden" or "already removed" and stop.
- Edit files with your own file tools, not shell one-liners (they differ between macOS, Linux and
  Windows). Commit, push and deploy the way this project already does; this skill adds no rule of
  its own.
- **Questions are a wizard** (SPEC §11.3): every choice is an `AskUserQuestion` call, never free
  text: 2–4 options, the recommended one first with "(Recommended)" at the end of its label, each
  question saying what you found so it stands on its own ("rawrrr is visible on app.acme.com with
  34 log calls in 12 files. How do you want to take it off?"), related questions in one call (up to
  4), and a `preview` where the user compares concrete things (the files and counts to remove, the
  privacy-page edit). "Other" is always offered by the tool.
- **Unattended runs ask nothing.** In `claude -p` or any run without a user: do only what the
  argument already chose (`hide` or `remove`); without one, stop and say the user must choose.
- `rawrrr-cli` is on PATH while the plugin is enabled; otherwise use
  `node "${CLAUDE_PLUGIN_ROOT}/bin/rawrrr-cli"`.

## 1. Find the state (read-only)

Run `rawrrr-cli project find` from the project root (it prints JSON; see the `integrate` skill,
step 0). Say what you found in one line, then:

- `state: null` (not signed in) and a snippet in the code: hiding needs sign-in. Run the `signIn`
  command it prints (`rawrrr-cli login --integrate`; the user approves in the browser), then run
  `project find` again. If the user only wants the code removed, you can skip sign-in.
- `state: "new"`, no snippet and no calls: nothing to remove. Say so and stop.
- `membership` in `gaps`: the project belongs to a workspace this account isn't in. You can remove
  the code, but hiding needs a member: give the dashboard link and suggest asking that workspace's
  admin.
- Otherwise note the project (`project.id`, `project.name`, `project.widget.visible`) and the code
  counts (`calls`, `snippet.files`).

## 2. Offer the two ways (one wizard call)

Unless the argument already chose, ask in **one** `AskUserQuestion` call:

1. **How to take it off** (header "Disintegrate"):
   - **Hide the tiger (Recommended)**: visitors stop seeing it right away, on every site, with no
     code change and no deploy. The snippet and log calls stay in the code and cost nothing while
     hidden. "Integrate rawrrr" shows it again in one step.
     (If `project.widget.visible` is already `hidden`, say it is already hidden and offer only
     **Remove fully** and **Leave it hidden**.)
   - **Remove fully**: take rawrrr out of the code: the snippet, every `Rawrrr.log`, `setContext`,
     `setUser` and `setLanguage` call, the helper and its types, `data-rawrrr` attributes, the CSP entries and
     widget-only build settings. Its `preview` lists the files and counts ("34 log calls in 12
     files").
2. **The rawrrr side** (header "rawrrr side"): **Keep the project (Recommended)**, **Turn the AI
   loop off**, or **Delete the project in the dashboard** (leave that option out with
   `--keep-project`). Ask it only when a project exists and you can reach it.
3. Only if a privacy page mentions the widget (header "Privacy page"): **Keep the paragraph until
   old reports are handled (Recommended)** or **Remove the paragraph**, with the proposed edit as
   the `preview`.

## 3a. Hide the tiger

```sh
rawrrr-cli project set <id> --widget hidden
```

That's all. Confirm the result says the tiger is hidden. No commit, no deploy. Go to step 5 for the
loop, if the user asked.

## 3b. Remove fully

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

## 4. Verify (remove only)

Build, lint and run the project's tests with its own scripts; fix what you broke. If the app runs
locally, open it and check the main screens load without console errors and without the tiger.
Ship it the way the project normally ships changes.

## 5. rawrrr side (only what the user chose)

Dashboard-only; give the user the link and what to press:

- **Loop off:** `<server>/app/p/<id>`, the AI loop tab, mode **Off**.
- **Delete:** `<server>/app/p/<id>`, settings, **Remove project** at the bottom (a workspace admin).
  Don't do it for them.

`<server>` is the rawrrr server in `project find` (`server`). If the AI loop ran on this machine,
its local checkout and state are untouched; mention `rawrrr-cli doctor` to see them.

## 6. Finish

Summarise in plain words: hidden (and how to show it again: "integrate rawrrr") or removed (files
changed, N calls, helper, attributes, CSP), what happened on rawrrr (kept, loop off, or delete link
given), and that GitHub issues, labels and the board are unchanged. To remove the plugin itself:
`/plugin uninstall rawrrr`.
