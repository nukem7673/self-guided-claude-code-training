# `kit/` — your scaffolding kit

Every challenge in `CHALLENGES.md` produces an artifact that lands
here. By the end of the curriculum, this directory holds a working
scaffolding kit you can carry into your next project.

This is the actual graduation deliverable. The apps you ship in each
round are the means; this kit is the end.

## Layout

```
kit/
├── README.md                ← this file
├── journal.md               ← challenge 03: your first reflection on
│                              working with Claude Code
├── .claude/
│   ├── agents/              ← challenge 06: your specialized agents
│   │   └── frontend-developer.md
│   └── commands/            ← challenge 05: your slash commands
│       └── route.md
├── pre-commit-hooks/        ← challenge 04: your guardrails
│   └── check-file-size.sh
├── schemas/                 ← challenge 07: your typed contracts
│   └── settings.ts
└── tests/                   ← challenge 08: your regression guards
    └── *.spec.ts
```

## Rules

- **You should understand every file in `kit/` line-by-line.** Use
  Claude Code however you like, but don't ship anything in here you
  couldn't re-derive in challenge 09 under time pressure.
- **Every file must have a header comment** explaining what it does
  and why it's shaped the way it is.
- **`/build-my-own <artifact>`** produces a skeleton at the correct
  path with TODO markers + design questions. You fill in the substance
  so the choices stick.
- **The kit is yours.** When you graduate, you take it with you to
  whatever project comes next.

See `GRADUATION.md` for the soft-cap milestone (when your kit is
"complete enough").

## How to verify

```
ls -la kit/
ls -la kit/.claude/agents/
ls -la kit/.claude/commands/
ls -la kit/pre-commit-hooks/
ls -la kit/schemas/
ls -la kit/tests/
```

Each subdirectory's README (if present) names what's expected there.
