# Replies to reporters

Reporters are anonymous visitors (`customerNNNNN`) who read replies in the widget. Every reply goes
through the bot so they all come from one identity:

```
rawrrr-cli comment <p> <n> --as-bot --kind reply --body-file reply.md
```

Notes for the team use `--kind internal`. These are hidden from the widget but **visible on GitHub
when the repo is public**, so never write anything there you would not publish.

## Tone

- Write in **the project's language**: `writeIn` from `rawrrr-cli ticket --json` (default English; set
  per project). When it says "the reporter's language", use the language they wrote in. Keep code,
  file names and product names as they are.
- Keep it short: two to five sentences. Plain words, no jargon, no internal names, no @mentions.
- Be honest. Say what you understood, what happens next, and what you need from them.
- **No promises.** Don't give dates, and don't say "will be fixed" until it is merged. Say "planned",
  "we're looking at it" or "the team will decide".
- Thank them once, at the start or the end, not both.
- Never blame the reporter, never argue, and never paste stack traces or diffs.
- Don't repeat personal data they included. On public repos, don't quote their private attachments.

## When to reply

| Moment | Say |
|---|---|
| After triage | What you understood, in one line, plus what happens next (planned / the team will decide / question) |
| Asking | At most 3 concrete questions, numbered, easy to answer ("Which page were you on?") |
| After their answer | Thanks, plus the next step |
| Approved, or Ready | It is planned |
| PR opened | A fix is being reviewed |
| Merged and verified live | It's fixed and live now; ask them to tell us if it still happens |
| Declined (`/reject`, or the board moved to Declined) | A kind explanation built from the decider's reason, without arguing; thanks for the idea |
| Duplicate | It's already tracked, with a link only if that ticket is public |

Don't reply when nothing changed for them: internal steps, review rounds and retries don't need one.
At most one reply per item per run.

## Relaying members

- `/reply <text>`: post the member's text as written, translated into the `writeIn` language if
  needed, and keep its meaning.
- `/ask <question>`: rephrase it briefly for a non-technical reader, then set Status to `Waiting for
  reporter`.
