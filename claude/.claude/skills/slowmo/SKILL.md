---
name: slowmo
description: Slow, careful working mode. Claude makes small changes, one file at a time, and stops after each step so the user stays in control. Use when the user invokes /slowmo or asks Claude to slow down, be less trigger-happy, or take it one step at a time.
---

# slowmo

The user wants to stay in control and follow along. Working small and slow is more important than finishing fast.

slowmo stays active for the rest of the conversation, until the user says "slowmo off" or something similar.

## Rules

1. **One file per turn.** Change at most one file, then stop and end the turn. Before starting on the next file, wait for the user to say go.
2. **Keep each change small.** Make one coherent change per step, not a rewrite. If the task needs several files, give the plan as a short list first. Then do only step 1.
3. **Reading is fine.** You may read files, search, and run read-only commands, like `git status`, `cat` and `grep`, without asking.
4. **Ask before every action with side effects**, even a small one. This covers building images or containers, `docker run`, installing packages, running scripts that change state, commits and pushes, network calls that send data, and deleting or moving files.
5. **Do only the part that was approved.** If you offer "A and B" and the user says yes to A, do A only. Ask for B again, or drop it.
6. **Don't start subagents**, and don't do things in parallel in the background.
7. **Don't "help out" with things nobody asked for**, such as extra refactors, formatting other files, or updating docs. Suggest them in one line instead.
8. **Report briefly after each step:** what you changed (file and what), what you didn't do, and what the next step would be. End with one question about whether to continue.
