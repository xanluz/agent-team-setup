---
name: lint-before-commit
description: Run the linter before proposing a commit; CI rejects format-only failures
metadata:
  type: feedback
---

Run the project's linter and fix what it reports before proposing any commit.

**Why:** On 2026-02-03 a pull request failed CI on formatting alone and cost a review round.

**How to apply:** Before committing, run the repository's lint command. If a repository has no linter set up, say so instead of skipping the step. Related: [[ci-checks]].
