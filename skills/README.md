# Skills

A skill is a folder with a `SKILL.md` file in `~/.claude/skills/<name>/`. The `description` in its frontmatter is in context in every session, so the agent knows the skill exists (manual-only skills are the exception, see below). The body loads only when the skill is used. That makes a skill cheap to keep around, as long as the description stays short and the body points to files instead of copying them.

## Pattern 1: a toolkit on disk, with a short summary skill

Large third-party toolkits (command-line apps, skill packs, review tools) live in their own folder outside the workspace, for example `~/apps/<toolkit>/`, frozen at a known version or commit, with their licence. A short summary skill ([`local-toolkit/SKILL.md`](local-toolkit/SKILL.md)) tells the agent:

- what the toolkit does and when to use it (the description),
- where it is and how to call it,
- its limits on this machine,
- how to update it.

Why: the toolkit costs one line of context until a task needs it, and it changes only when I update it, not whenever its authors push. Hooks and auto-updaters that a pack ships with stay uninstalled. A vendored skill keeps a comment with its source, version, date, licence and any changes from upstream.

## Pattern 2: manual-only skills

```yaml
disable-model-invocation: true
```

With this line in the frontmatter, the agent never starts the skill on its own: it runs only when I type `/<name>`. Its description also stays out of the agent's context until then, so a manual-only skill costs nothing until it is used. I use it for workflows that are expensive, opinionated or that take over a session, such as a full development methodology or a code-review tool ([`manual-workflow/SKILL.md`](manual-workflow/SKILL.md)).

A manual-only skill also states:

- **Scope:** this task only; afterwards, back to normal working.
- **Precedence:** the workspace agent-team rules and a repository's own `AGENTS.md` win over the pack's own instructions. A pack that says "dispatch five subagents" still follows the model and effort rules.
