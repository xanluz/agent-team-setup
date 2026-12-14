---
name: <workflow-name>
description: Manual-only entry point to <workflow>. Runs only when <Name> types /<workflow-name>.
disable-model-invocation: true
argument-hint: "[task]"
---

# <Workflow name> (manual entry)

<Name> started this workflow for: $ARGUMENTS

The pack is stored at `<absolute path>` (<source>, <licence>, frozen at <version>). Its plugin, hooks and auto-updates are not installed.

## How to run it

1. Read `<path to the pack's entry SKILL.md>` and follow it for this task.
2. Where the pack refers to another of its skills, read that skill's `SKILL.md` from the pack folder with the Read tool instead of loading it as a skill.
3. Scope: this task only. Once it is delivered, or <Name> says stop, return to normal working. Never open the pack when <Name> has not typed the command.

## Precedence

- The agent-team rules in the workspace `AGENTS.md` win over the pack's own dispatch and model guidance: the orchestrator still sets an explicit model and effort for every subagent and announces each launch in one line.
- A repository's own `AGENTS.md` and conventions win over the pack for work in that repository.
