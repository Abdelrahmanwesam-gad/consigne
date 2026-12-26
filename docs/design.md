# consigne: design notes

Status: design settled in outline, 2026-12-26. None of the features below is
built yet.

consigne manages a user's global agent instructions: the user-level files that
coding agents such as Claude Code and Codex load in every session.

The name is French. A *consigne* is a standing instruction or order, and also
a left-luggage office, which covers both halves of the tool: the rules, and
the stored copies of them.

## The problem

Global instructions tend to grow into one hand-kept file that mixes personal
preferences, machine notes, tool conventions and blocks written by other
programs' installers. That causes several problems:

- All of it loads in every session, relevant or not.
- Each agent reads a different file (`~/.claude/CLAUDE.md`,
  `~/.codex/AGENTS.md`), and they can drift apart.
- Nothing shows which rules are stale, duplicated or contradictory.
- Unless the user versions the files, an unwanted change has no history to
  recover from.

Joining files together is easy. The harder and more valuable part is knowing
which rules are stale, conflicting or never relevant.

## Scope

**In scope:** global (user-level) instruction files only.

**Out of scope:**

- Project-level instructions.
- Deploying skills or plugins.
- Elaborate version control. Backups are plain timestamped copies.

**Not in the first version:** targeting fragments by directory. Global files
load everywhere, so it needs a mechanism beyond rendering.

## Decisions

The settled questions are in [decisions.md](decisions.md).

## Features

### Backups

When an instruction file changes, consigne saves a copy with a timestamp in
its filename.

- **Catching changes.** consigne takes a copy before each of its own writes.
  Hand edits and other installers bypass it, so a session-start hook catches
  those. Several edits between sessions are saved as one copy.
- **Skipping duplicates.** A copy is saved only when the content differs from
  the last copy of that file.
- **Location.** Copies live in consigne's own state directory, such as
  `~/.local/state/consigne/`, so agents don't load them.
- **Retention.** Copies are kept forever.
- **Restoring.** A restore command lists the copies, shows a diff, and backs
  up the current file before replacing it, so a restore can be undone.

### Audit

Reports, without changing anything:

- size, since everything in these files loads in every session;
- duplicate rules;
- references to paths or commands that no longer exist;
- contradictory rules, through the agent skill rather than the command.

### Fragments

Instructions are kept as small named fragments and assembled into each
agent's file.

- **Sources:** the user's own fragments, plus ones that tools or teams
  publish. Each has a recorded origin.
- **Targeting:** by agent or machine, so a rule loads only where it applies.

### Rendering

consigne writes each agent's native file, in full, from the fragments.

- It shows a preview before it writes.
- Each rendered file starts with a marker line (see *The marker*).
- When the file was edited by hand, it stops, shows the diff, and offers to
  move the edit into a fragment.
- It recognizes the markers of known tools and preserves their blocks.
- It offers to import any other text it doesn't recognize as a fragment. It
  never drops that text silently.

### The marker

Every file consigne renders starts with this line:

```
<!-- Managed by consigne. Edit the fragments, not this file. -->
```

It tells people and agents not to edit the file directly, and lets other tools
see that consigne manages it without consigne installed or any knowledge of
its config or state. The wording is a contract with those tools, so settle it
before rendering ships and don't change it casually afterwards.

The marker says who manages the file, not that its content is current.
Reporting hand edits and out-of-date files is consigne's job.

## Build order

1. **Backups**, with the session-start hook and the restore command.
2. **Audit:** the mechanical checks, then the skill for contradictions.
3. **Fragments and rendering.**
4. **Targeting by agent and machine, and published fragments.**

## To work out while building

None of these blocks the backups.

1. Which file Antigravity reads global instructions from, and whether a
   user-level session-start hook works there.
2. Whether the agent plugin carries the session-start hook or the command
   installs it.
3. Which tools' markers to recognize first, and whether users can add more.
4. What happens when an installer writes its block again after the user
   imported it as a fragment.
5. Where fragments and the config live, and their format.
6. Which stage the TUI arrives in.
