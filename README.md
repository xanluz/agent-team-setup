# Agent team setup

How I run a small team of AI agents in my daily work. One orchestrator plans, writes briefs, checks results and talks to me. Short-lived subagents do the hands-on work, each on a model and reasoning effort chosen for its task. Memory and skills load only what a session needs.

This repository holds the patterns and fill-in templates. My own files stay private.

**Who I am.** I'm Alexandre Luz, co-founder and CEO of BrickAI in Lisbon. We deploy AI agents for businesses on Cloudflare. I design the systems and write the specifications. AI coding agents (Anthropic's Claude Code and OpenAI's Codex) write most of the code, separate AI reviewers check each change, and I approve merges and authorise every production change. The setup below is what keeps that way of working reliable and affordable.

## At a glance

```mermaid
flowchart TD
    Me([Me]) <--> O["Orchestrator<br/>plans, briefs, checks, reports"]
    O -->|Haiku, low| A["Searches, logs, summaries, test runs"]
    O -->|Haiku, medium or high| B["Scripts, fixtures, test fixes"]
    O -->|Opus, high| C["Feature work"]
    O -->|Opus, high or xhigh| D["Final review before publish, merge or deploy"]
    W[("AGENTS.md<br/>Soul, Agent, User")] -.-> O
    M[("Memory index")] -.-> O
    K[("Skills, on demand")] -.-> O
```

## What's here

| Path | What it shows |
|---|---|
| [`workspace/AGENTS.md`](workspace/AGENTS.md) | The entry file both Claude Code and Codex load. It points to three files and holds the agent-team rules. |
| [`workspace/Soul.md`](workspace/Soul.md) | Template: the assistant's identity, tone and mission. |
| [`workspace/Agent.md`](workspace/Agent.md) | Template: how the assistant executes: authority, repositories, remote access, continuity, privacy. |
| [`workspace/User.md`](workspace/User.md) | Template: the person it works for, their preferences and current context. |
| [`memory/`](memory/) | One fact per file: the format, the index, the rules for what to save, and four made-up examples. |
| [`skills/`](skills/) | Two skill patterns: a short summary skill for a toolkit kept on disk, and a manual-only skill. |

## 1. One orchestrator, short-lived subagents

The orchestrator is the agent I talk to. It reasons, plans, writes briefs, checks results and reports. Hands-on work goes to subagents it creates for each task: reading and searching code, writing code, running tests and builds, research and reviews. There are no preset agents; each brief is written for the job in front of it. The agents do the work; merges, production changes and anything public wait for my yes.

Every launch sets a model and a reasoning effort, and the orchestrator tells me in one line: role, model, effort and task. The line tells me what is running, so I can stop anything I don't want.

Haiku, Sonnet, Opus and Fable are Anthropic's Claude models, from cheapest to strongest. Reasoning effort (low, medium, high, xhigh, max) sets how much a model thinks before it answers.

| Work | Model | Effort |
|---|---|---|
| Searches, lookups, log reading, summaries, test runs | Haiku | low |
| Contained coding, scripts, fixtures, test fixes, data checks | Haiku | medium or high |
| Feature work on company repositories | Opus | high |
| Final review before publish, merge or deploy | Opus | high; xhigh for risky changes |
| Architecture, hard bugs, decisions | Orchestrator, or Opus | high |

Sonnet covers the middle: work where Haiku is not enough and Opus is not justified. Fable, the premium model, is never a default. It is used only when an Opus attempt has failed or a single wrong judgment would be very costly, and the launch line says why.

Why this shape:

- **Cost.** At API list prices, which I use as a proxy for plan usage, a token on Sonnet costs 20 times what it costs on Haiku, on Opus 40 times and on Fable 80 times (Claude 5 family, checked December 2026). Putting bulk reading on the cheap model and judgment on the strong one is most of the saving.
- **Clean context.** The orchestrator keeps conclusions, not file dumps, so a long session stays sharp.
- **Control.** One line per launch means I see every agent as it starts and can stop one I don't want.

The habits matter more than the table: tight briefs, so agents don't explore; one agent per job; no re-running a check that passed; no asking an agent to re-read a large file it has already reported on. One rule guards against false economy: don't start on a cheaper model as a gamble, because a failed attempt plus a retry on Opus costs more than Opus alone. And the orchestrator still does small things itself, such as reading one file or running one command, when a subagent would cost more than it saves.

## 2. One entry file, three separate files

`AGENTS.md` is the file both Claude Code and Codex load when they start in the workspace. It stays short: it points to three files and holds the rules every task shares.

- `Soul.md`: who the assistant is, how it talks and behaves, what it is for.
- `Agent.md`: how it executes: what it may do without asking, how it works in repositories, where deployments run, how work continues across devices, what stays private.
- `User.md`: the person it works for: preferences, current setup, privacy boundaries.

The three change at different speeds: identity rarely, execution rules as the setup evolves, the person's context most often. Separate files keep each edit small and make it obvious which files are private. Rules that only one tool understands go in a marked section (the agent-team section ends with "Codex ignores this section"), so one setup serves both tools.

The workspace is not a code repository. Company code lives in its own GitHub repositories, each with its own `AGENTS.md`, and these personal files never go into them.

## 3. Memory: one fact per file

Claude Code keeps a file-based memory for each project. I hold it to a few conventions:

- One fact per file, with a one-line description the agent uses to decide whether the fact is relevant.
- Four types: who the person is (`user`), corrections and confirmed ways of working (`feedback`), ongoing work and decisions (`project`), and pointers to outside resources (`reference`).
- Feedback and project memories carry a **Why** line and a **How to apply** line, so the agent can judge an edge case instead of applying a rule blindly.
- `MEMORY.md` is an index, one line per memory, loaded at the start of every session. Content never goes in the index.
- Dates are absolute. Before saving, the agent looks for an existing memory to update. Wrong memories are deleted, not left to contradict newer ones.
- Not saved: what the code or git history already records, what only mattered to one conversation, and raw tool output. Only the decision taken on it is kept.

Format, rules and examples: [`memory/`](memory/).

## 4. Skills: loaded only when needed

A skill is a folder with a `SKILL.md`. Its one-line description sits in context in every session, so the agent knows the skill exists; the body loads only when the skill is used. Two patterns keep that cheap and predictable:

- **Toolkits on disk, with a short summary skill.** Third-party toolkits (command-line apps, large skill packs) live outside the workspace, frozen at a known version, with their licence. A short skill says what the toolkit does, when to use it, where it is and how to call it. A large toolkit costs one line of context until it's needed, and changes only when I update it.
- **Manual-only skills.** With `disable-model-invocation: true` in the frontmatter, the agent never starts the skill by itself, and even its description stays out of context until I type its command. So a manual-only skill costs nothing until I use it. I use this for workflows that are expensive or take over a session, such as a full development methodology or a code-review tool. The skill limits itself to the current task, and the workspace rules win over the pack's own.

Templates: [`skills/`](skills/).

## 5. The same idea in production

The agents we deploy at BrickAI are built the same way: agents do the work, and a person approves what changes. In general terms:

- Each client gets its own deployment of a shared core, with separate staging and production. The platform is JavaScript on Cloudflare Workers.
- Agents read from the client's systems and from outside sources. Changes they propose to a client's data wait for a person's approval; routine jobs run within rules agreed with the client.
- A direct edit to a client's online store starts as a preview that returns a digest of the exact change. Applying it needs that digest plus an explicit confirmation. Bulk edits there keep a before-state, a receipt for each item and a rollback script.
- Agent state lives in Durable Objects, records in D1, files in R2, and long-running, retryable jobs in Queues and Workflows. Model calls go through AI Gateway, so spend is tracked per client.

## Using the templates

1. Copy the four files in `workspace/` into the folder where you start Claude Code or Codex, so `AGENTS.md` sits at its top level.
2. Replace every `<placeholder>` in `Soul.md`, `Agent.md` and `User.md`.
3. Adjust the model table and relative costs in `AGENTS.md` to your plan and current prices.
4. Put skills in `~/.claude/skills/<name>/SKILL.md`.

## How this repository was made

With the setup it describes. I set the scope and the privacy rules, an agent drafted the files, a separate agent reviewed them, and I approved publishing.

## Licence

[MIT](LICENSE)
