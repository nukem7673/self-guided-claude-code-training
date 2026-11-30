# `kit/.claude/agents/` — your specialized agents

Each `.md` file here is an agent you authored — a frozen role with
its own prompt, stop criteria, allowed patterns, and forbidden
patterns.

Challenge 06 produces your first one: `frontend-developer.md`.

## Required structure

An agent file has YAML frontmatter (`name`, `description`, `model`,
`maxTurns`) and a body with at minimum these sections:

- **Stop Criteria** — when this agent should exit early
- **What you do** — primary responsibility
- **Allowed patterns** — what this agent should use
- **Forbidden patterns** — what this agent must avoid
- **Output format** — what its final output should look like

See `/build-my-own agent-definition` for a skeleton template.

## Naming

Use kebab-case matching the `name` in frontmatter. Examples:

- `frontend-developer.md`
- `backend-developer.md`
- `playwright-tester.md`

When you invoke via the Task tool, you reference the `name` field
(not the filename).
