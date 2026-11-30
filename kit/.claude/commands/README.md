# `kit/.claude/commands/` — your slash commands

Each `.md` file here is a slash command you authored — a frozen
prompt invokable with `/<name>`.

Challenge 05 produces your first one: `route.md`.

## Commands ↔ skills (as of 2026)

Per current Claude Code docs, custom commands have been merged into
skills:

- `kit/.claude/commands/<name>.md` and
  `kit/.claude/skills/<name>/SKILL.md` both create `/<name>`.
- The `.md`-in-`commands/` form is fine for single-file commands.
- The directory-in-`skills/` form adds: supporting files (templates,
  example outputs, scripts), `disable-model-invocation` to gate manual
  invocation, dynamic context injection via `` !`cmd` `` blocks.

This kit uses the `commands/` form for simplicity. If a command grows
beyond a single file (you want to bundle a template or script), move
it to `kit/.claude/skills/<name>/SKILL.md`. Same frontmatter shape;
no rename of the slash command needed.

## Required structure

A command file has:

- **Title** — `# /<name>`
- **What this does** — short description
- **When to invoke** — concrete situations
- **How to invoke** — usage example
- **Instructions to the LLM** — the actual prompt

See `/build-my-own slash-command` for a skeleton template.

## Naming

Filename matches the slash command. `route.md` → `/route`.
