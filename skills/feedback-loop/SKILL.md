---
name: feedback-loop
description: Old name of iterate-ai-loop, kept so loops set up before the rename keep working. Use /rawrrr:iterate-ai-loop instead.
argument-hint: "[tick|watch]"
disable-model-invocation: true
---

# Renamed: use `iterate-ai-loop`

This skill is now **`iterate-ai-loop`** (`/rawrrr:iterate-ai-loop`). This stub stays so that crons, launchd jobs,
GitHub Actions and routines written before the rename keep working.

Read `../iterate-ai-loop/SKILL.md` (next to this folder, in the same plugin copy) and follow it exactly, with the same
arguments you were given (`tick`, `watch` or none). Then tell the user once, in one line, that the command is now
`/rawrrr:iterate-ai-loop` and that `/rawrrr:loop-setup` can update their loop to the new name.
