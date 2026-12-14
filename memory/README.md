# Memory: one fact per file

Claude Code keeps a file-based memory for each project, in `~/.claude/projects/<project>/memory/`. `MEMORY.md` is the index, loaded into context at the start of every session; each fact lives in its own file. This folder shows the format and the rules it follows. The memories in [`example/`](example/) are made up.

## File format

```markdown
---
name: lint-before-commit
description: Run the linter before proposing a commit; CI rejects format-only failures
metadata:
  type: feedback
---

Run the project's linter and fix what it reports before proposing any commit.

**Why:** On 2026-02-03 a pull request failed CI on formatting alone and cost a review round.

**How to apply:** Before committing, run the repository's lint command. If a repository has no linter set up, say so instead of skipping the step. Related: [[ci-checks]].
```

- `name`: a short kebab-case slug, also used as the file name.
- `description`: one line. The agent uses it to decide whether the memory is relevant, so it names the specific subject, not just the topic.
- `metadata.type`: one of the four types below.
- Body: the fact first. Feedback and project memories add a **Why:** line and a **How to apply:** line.
- Links: `[[other-memory-name]]`. A link to a memory that does not exist yet is fine: it marks something worth writing later.

## Four types

| Type | Holds | Example |
|---|---|---|
| `user` | Who the person is: role, expertise, preferences | [`timezone-for-dates.md`](example/timezone-for-dates.md) |
| `feedback` | Corrections and confirmed ways of working, with the reason | [`lint-before-commit.md`](example/lint-before-commit.md) |
| `project` | Ongoing work, decisions and constraints the code does not show | [`staging-schema-freeze.md`](example/staging-schema-freeze.md) |
| `reference` | Pointers to outside resources: dashboards, runbooks, tickets | [`on-call-runbook.md`](example/on-call-runbook.md) |

## The index

[`MEMORY.md`](example/MEMORY.md) holds one line per memory and nothing else:

```markdown
- [Lint before commit](lint-before-commit.md) — run the linter before proposing a commit; CI rejects format-only failures
```

The index is loaded in every session, so it stays short. Details live in the files and are read only when relevant.

## What is worth saving

Save:

- Decisions, with the reason and an absolute date ("2026-12-11", never "yesterday").
- Corrections and confirmed approaches, with the reason, so the next session neither repeats the mistake nor drops what worked.
- Facts the code cannot show: who decides what, constraints, deadlines, where an outside resource lives.

Do not save:

- What the repository already records: code structure, past fixes, git history.
- What only mattered to one conversation.
- Raw output from a tool or connector. It belongs in the answer. Keep only the decision taken on it, or a bare pointer such as a URL or a ticket number.
- Secrets, tokens, or personal detail the work does not need.

Before saving, look for a memory that already covers the fact and update it instead of adding a duplicate. Delete a memory that turns out to be wrong.

## Reading memories

A memory is background: it was true when it was written. Before acting on one that names a file, function or flag, check that it still exists. When a memory conflicts with what the person says now, the person wins.

## Upkeep

Now and then, run a consolidation pass: merge duplicates, fix stale facts, prune the index.
