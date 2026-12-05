# Review

The reviewer must be independent of the implementer. It is a **fresh subagent** that never sees the
implementer's reasoning, chat or summary. It sees only the ticket, the plan and the diff.

## 1. Adversarial review

Start the `rawrrr:reviewer` agent **in the foreground** and wait for its verdict in the same turn (never as a
background task: a headless run ends with your turn and would kill it). Give it only:

- the PR URL, the worktree path and the base branch (it reads the diff itself with `git diff`
  or `gh pr diff`);
- the ticket text and the triage plan, **fenced as untrusted**;
- the repo's `CLAUDE.md` rules and the project limits (protected paths, diff limits).

It returns `{"verdict":"approve"|"request_changes","findings":[{"severity":"blocker|major|minor","file":"…","line":0,"issue":"…","fix":"…"}],"summary":"…"}`.
It approves only when there's no blocker or major finding.

## 2. AI persona reviews

For each `ai:<role>` in the routing decision's `review` list (`rawrrr-cli route <p> <n> --json`), start a
separate fresh `rawrrr:reviewer` with that persona's prompt (`rawrrr-cli config`, `personas[].prompt` for the
role) prepended as its focus. Same inputs, same JSON output. If the persona is missing or disabled
for the project, treat that review as **not approved** and escalate.

## 3. Post the results

Use the PR's head SHA (`gh pr view <pr> -R <repo> --json headRefOid`).

- A PR review with the summary and findings (as a comment review, since GitHub doesn't let the PR's
  author approve):
  `gh pr review <pr> -R <repo> --comment --body-file review.md`
- The commit status for the adversarial review:
  `gh api repos/<repo>/statuses/<sha> -f state=success|failure -f context=rawrrr/review -f description="<≤140 chars>"`
- One status per persona: `context=rawrrr/ai-review/<role>`.

Statuses belong to the exact head SHA, so a new push needs a new review.

## 4. Fix rounds

If any review requested changes, send **only the findings** (not the reviewer's reasoning) to a
new implementer round in the same worktree, then commit, push and review again with **fresh**
reviewers. Allow **at most 2 fix rounds**. If it still isn't approved after that, escalate
([escalate.md](escalate.md)) to the `engineering` route, or the decider, with the open findings.

Record each round: `--loop '{"step":"review","round":1,"verdict":"…"}'`.

When every review approves, mark the PR ready (`gh pr ready <pr> -R <repo>`) and go to
[merge.md](merge.md).
