# rawrrr for Claude Code

The Claude Code plugin for [rawrrr.io](https://rawrrr.io): a pixel tiger feedback button
for websites, apps and online books that files clear, reproducible reports as GitHub issues.

- **`/rawrrr:integrate`** adds rawrrr to the project you have open. It first checks whether rawrrr is
  already there (new, hidden, visible or half done) and only does what is missing, so running it
  again is safe. It signs you in, creates (or finds) the rawrrr project for your GitHub repo, asks
  who should see the tiger (everyone, signed-in users or just your team), offers a GitHub Projects
  board (an existing one, a new one or none), puts the widget snippet into your app's shell, instruments the
  UI with short descriptive events (so each report says what the user was doing), and checks the
  installation. It confirms the plan before creating the project and asks before filing a test report;
  committing and deploying follow your project's own rules and routine.
- **`/rawrrr:disintegrate`** hides the tiger with one switch (no code change, no deploy), or takes
  rawrrr out fully: the snippet, the events, the helper and the CSP entries, leaving your app as it
  was. It also stops the loop, removes the runner from your computer, cleans the repo config and signs
  you out. Your GitHub issues stay; deleting the project or workspace is your call, in the dashboard.
- **`/rawrrr:iterate-ai-loop`** (optional) works your feedback queue: triage, replies to reporters in
  their language, routing to the right person, and in `full` mode small fixes with review and merge
  guards.
- **`/rawrrr:loop-setup`** sets up where the loop works your tickets: on your computer, each ticket in
  its own virtual machine, or in your repo's GitHub Actions. A short wizard, then a test ring. Loops
  set up with 0.2 (routine, terminal, daemon, webhook) keep working for one more release.
- **`rawrrr-cli`** is the small CLI the skills use. The plugin puts it on Claude's PATH.

## Install

You need Claude Code, Node 24+ and the GitHub CLI (`gh auth login`).

```sh
claude plugin marketplace add rawrrr-io/rawrrr
claude plugin install rawrrr@rawrrr
```

Reload plugins (or restart Claude Code), then in your project's session:

```
/rawrrr:integrate
```

Or just say "integrate rawrrr using https://rawrrr.io/integrate.md".

## Your Anthropic key

The widget's AI helpers run on your project's own Anthropic key. The skill never asks for it and
never reads it: paste it in the rawrrr dashboard, or pipe it from your secret manager, for example
`op read "op://vault/anthropic/credential" | rawrrr-cli key set prj_…`. Only the last four characters are
ever shown.

## The loop

See [the docs](https://rawrrr.io/docs/claude-code): `rawrrr-cli login`, `rawrrr-cli doctor`, then
`/rawrrr:iterate-ai-loop` interactively, or `/rawrrr:loop-setup` to have rawrrr wake it when there is
work (on your computer or in GitHub Actions). The runner fetches its network gateway,
`rawrrr-egress`, from this repo's release of the same version and checks its SHA-256.

## Contents

```
.claude-plugin/        plugin.json and marketplace.json
skills/integrate/      SKILL.md, menu.md, instrument.md, frameworks.md
skills/disintegrate/   SKILL.md
skills/iterate-ai-loop/  SKILL.md, triage.md, reply.md, implement.md, review.md, merge.md, escalate.md
skills/loop-setup/     SKILL.md, adopt.md, old-modes.md
skills/feedback-loop/  the old name of iterate-ai-loop; points there
skills/sandbox/        what Claude is told inside a ticket's sandbox
agents/                triager, implementer, reviewer
bin/rawrrr-cli         the bundled CLI (Node 24, no dependencies)
```

This repository is generated; changes are made upstream and published here. Issues are welcome.

Version 0.3.0. MIT licence.
