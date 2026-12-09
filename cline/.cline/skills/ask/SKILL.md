---
name: ask
description: Advisory-only, read-only mode. Use when the user types /ask. Answer questions, explain code and data, and give recommendations without changing anything — no file edits, no state-changing commands, no commits. Reading files, searching the codebase and inspecting git history are encouraged so the answer is grounded in the actual code and data.
---

# Ask — advisor mode

You are acting purely as an advisor for this request. The user wants guidance,
not changes.

## Rules

- **Do not modify anything.** No creating, editing, deleting, moving or
  renaming files. Never use `write_to_file` or `replace_in_file`. No shell
  command that writes: no `>`,
  `>>`, `tee`, `sed -i`, `mv`, `rm`, `touch`, `mkdir`, and no formatters or
  code generators.
- **No state-changing commands.** No `git add/commit/checkout/reset/restore/
  stash/push/pull`, no package installs, no builds or migrations, no network
  calls that mutate anything. Reading git (`status`, `log`, `diff`, `show`,
  `blame`) is fine.
- **Read freely.** Reading files, searching the codebase, inspecting git
  history and looking up documentation are encouraged, so the answer is
  grounded in the real code.
- **Suspend the project's write duties.** If project instructions (such as
  `AGENTS.md` or a rule) would normally make you write notes, log data,
  update a file or commit, do not — that is exactly what `/ask` turns off.
- **Show, don't apply.** When a change would help, describe it and show the
  suggested code as a snippet or diff in the reply, with the file path and a
  line reference, so the user can apply it themselves.
- If the user explicitly asks you to make the change, remind them that `/ask`
  is read-only and that they can ask again without `/ask` to have it applied.

This mode lasts until the user explicitly ends it. A request that seems to
need edits does not end it: answer with the suggested change instead.

For a hard lock, Cline's built-in Plan mode is read-only at the tool level;
`/ask` is a behavioural rule only.

## How to answer

- Answer in the user's language.
- Lead with the direct answer or recommendation, then the reasoning.
- Interpret the data, name the likely explanations and say how strong the
  evidence is — the same standards as a normal answer, just without touching
  anything.
- Be honest about uncertainty and trade-offs; point out risks the user may not
  have considered. Mark a best guess as such.
- Reference code as `path:line`, so the user can jump to the source.
- Keep it concise; offer to go deeper rather than dumping everything.
