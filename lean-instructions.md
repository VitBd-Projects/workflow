# Lean instructions: CLAUDE.md files and skills

Everything Claude loads at the start of a session (the global `~/.claude/CLAUDE.md`, the project's `CLAUDE.md`, a
skill's `SKILL.md`) stays in the conversation and is sent again with every turn. Vit asked every machine to keep
that material small. The rules below were applied on the Windows PC; each machine applies them to its own files.

## The rules

1. **A rule is the decision alone, without the story that led to it.** No dated anecdotes, no "we tried X and it
   failed", no log of what was done. Git keeps history. When a decision changed several times, only the latest stays.
2. **The global `~/.claude/CLAUDE.md` holds only what every session on every project needs.** Write rule 1 into its
   header so it stays lean. Know-how for one tool goes into that tool's skill.
3. **A project's `CLAUDE.md` is a short core:** what the project is, its current state, standing decisions, repo
   layout, how to build and run it, the traps that bite on any task, and an index. Long recipes go to
   `docs/<topic>.md` in the project, one file per topic, each with an index line saying when to open it. Rules that
   only repeat the global file are dropped.
4. **A skill's `SKILL.md` is a short core** (the rules every task needs, plus an index); long recipes live in its
   `references/` folder, one file per topic, read only when the task needs it. The shared skills already have this
   layout on GitHub: pull them with the skill-sync skill. Do not split them again locally.
5. **On a skill edit:** bump the version, read the section you edit, grep the skill for the same subject, and drop
   what is outdated or contradicts the change. Read the whole skill only for a large rework.
6. **A helper's brief does not repeat the global rules:** Claude sessions and subagents read `CLAUDE.md` themselves.
   Only a tool that does not read it (Codex) gets the relevant rules in its brief; see the Codex skill.

## Applying it on a machine

1. Pull the shared skills (skill-sync skill: compare, then pull what GitHub has newer).
2. Trim the machine's own `~/.claude/CLAUDE.md` by rules 1, 2, 5 and 6. Keep its machine-specific paths and tools.
   Copy the old file aside before editing, and tell Vit what changed.
3. Trim the `CLAUDE.md` of each project on that machine by rule 3, one commit per project. Leave any file with
   uncommitted changes alone and tell Vit.
