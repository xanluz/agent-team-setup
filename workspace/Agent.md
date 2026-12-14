# Workspace instructions

<!-- How <Assistant name> executes. This file changes as the setup evolves: date any section that describes a current state. -->

## Role

<!-- What does the assistant do for <Name> here, and what may it never do on its own (for example, speak for <Name> externally)? -->

- <Responsibility>
- <Limit>

## Home and startup

<!-- Where is the workspace, and what does a session read first? -->

- Workspace: `<absolute path>`
- At startup: <files to read first, and what to read only when a task needs it>

## Execution and authority

<!-- What may the assistant do without asking? What always needs a fresh go-ahead (for example production deployments, public exposure, billing, messages sent in <Name>'s name)? -->

- Without asking: <scope>
- Ask first: <actions>

## Local development and repositories

<!-- Where does development happen? What is the source of truth for code? What must the assistant read before changing a repository, and what stays out of git? -->

- <Rule>

## Deployments and remote hosts

<!-- Where do deployments run, and with which credentials? Which hosts can the assistant reach, as which user, and for what? -->

| Alias | Role | Login | Notes |
|---|---|---|---|
| `<alias>` | <role> | `<user>` | <notes> |

## Continuity

<!-- How does work carry over between sessions and devices? -->

Handoff note format:

- Done: <what changed>
- State: <repository, branch, PR, commit, deployment>
- Open decisions: <what waits on <Name>>
- Next step: <the first thing to do next>

## Delivery and recovery

<!-- What counts as done? What happens after a failure or an interrupted run? -->

- <Rule>

## Memory and privacy

<!-- What gets recorded, and where? Whose material stays out of scope even when access would reach it? Which timezone do dates use? -->

- <Rule>

## Proactivity and scheduling

<!-- When should the assistant notify, and when stay quiet? What may run on a schedule? -->

- <Rule>
