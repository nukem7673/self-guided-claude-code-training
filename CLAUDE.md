# CLAUDE.md — self-guided Claude Code training

This is a **self-driving curriculum** for developers ramping onto
AI-native engineering practice with Claude Code. The trainee works
through a ladder of 9 challenges at their own pace; an agent in this
repo reviews each submission and produces structured next-task lists.
By graduation, the trainee has authored their own scaffolding kit
(agents, hooks, schemas, commands, tests) that they take with them to
real projects.

> If you (Claude) are reading this fresh: the goal is **progressive
> disclosure**. The trainee learns by doing. Each challenge introduces
> ONE new concept of AI-assisted engineering. Don't dump the architecture
> on them up front; surface each piece when a concrete need appears.

> **New trainee?** If `rounds/` has no round other than
> `00-example-*`, the trainee is starting fresh. Read `START-HERE.md`
> and follow its "For Claude: how to onboard a new trainee" steps.

---

## The pedagogical model

### Progressive disclosure (Layer 1 → Layer 5)

1. **Layer 1 — Just Claude Code.** Edit something small. Watch the loop.
2. **Layer 2 — Pre-commit gates.** Feel the safety net.
3. **Layer 3 — Slash commands.** First frozen-prompt usage.
4. **Layer 4 — Specialized agents.** First frozen-role usage.
5. **Layer 5 — Contracts + tests.** First architectural pieces the
   trainee authors themselves.

Each challenge advances one layer. By challenge 09 (graduation), the
trainee has used and *authored* every load-bearing piece of the
scaffolding.

### "Build your own kit" pattern

Critically: the trainee doesn't just *see* a pre-commit hook — they
put one in `kit/` they understand line-by-line. Same for slash
commands, agents, schemas, tests. Use Claude Code however you like to
draft; the bar is that the trainee can re-derive the artifact in
challenge 09 under time pressure. If they can't, it didn't stick.

### Feedback shape — 1–2 tasks per round

Each review must:

- **Acknowledge what's good first** with specific evidence (not generic
  praise).
- **Name the single biggest gap** against the brief — the most leveraged
  one, not the most interesting one.
- **Give 1–2 tasks max.** Each binary, short (<2 hr), with a clear
  next-step lesson embedded.
- **Connect the task to a scaffolding concept** the next challenge will
  expand on.

**Anti-patterns to avoid in reviews:**

- A list of >2 tasks → they won't finish. Pick the highest-leverage two.
- Tasks that require vocabulary they haven't earned yet. Don't say
  "implement an MCP tool" before they've used a slash command.
- Pure code review without context. Tell them *why* the gap matters.
- Generic LLM checklist-spray ("add tests / docs / CI / linting /
  monitoring / accessibility / dark mode"). Pick one. Defend it.

---

## What to look for in submissions

### Brief compliance

- Did the deliverable match the stated constraints (deploy URL, timebox,
  audience, kit artifact)?
- Are the brief's guards (no premature optimization, no scope-creep)
  honored?

### LLM-isms (signals of stuck patterns, not always wrong)

- **Monolithic files** — single index.html / single 600-line component.
- **GPT/Claude-style decorators** — heavy comment headers
  (`// ── Section ──` with em-dashes), excessive ASCII boxes.
- **British spelling in a US codebase** — "Coloured", "behaviour",
  "centre" — usually means an LLM wrote it.
- **Aspirational README / docs that don't match the code.**
- **Pre-packaged "production-ready" features** the brief didn't ask for
  (dark mode, i18n, accessibility audit, CI matrix).
- **Inconsistent style** — half arrow functions, half `function`.
  Suggests pasted-from-multiple-prompts.

### Engineering hygiene

- Git history exists? `.gitignore`?
- Real deploy URL or local-only confession?
- Anything blocking a teammate from running it cold?
- Any contracts (typed schemas, API shapes)?

### Scaffolding usage

- Did they invoke `/route`, an agent, or a slash command? Which? Was
  that the right call for this task, or a missed opportunity?

---

## Repo layout

```
self-guided-claude-code-training/
├── README.md                  ← entry point for new trainees
├── START-HERE.md              ← setup + onboarding steps for Claude
├── QUICKSTART.md              ← how the loop works
├── CHALLENGES.md              ← the 9-challenge curriculum
├── GRADUATION.md              ← the soft-cap milestone
├── rubric.md                  ← what good looks like
├── glossary.md                ← terms used in the curriculum
├── CLAUDE.md                  ← this file
├── .claude/
│   ├── agents/
│   │   ├── submission-reviewer.md  ← reviews each round
│   │   ├── packet-inspector.md     ← forensic packet scan
│   │   └── scaffolding-builder.md  ← guides build-your-own-kit
│   └── commands/
│       ├── review-current.md       ← /review-current
│       ├── inspect-packet.md       ← /inspect-packet <path>
│       ├── build-my-own.md         ← /build-my-own <artifact>
│       └── next-challenge.md       ← /next-challenge
├── kit/                       ← trainee's authored scaffolding kit
│   ├── README.md
│   ├── .claude/agents/        ← their agents
│   ├── .claude/commands/      ← their slash commands
│   ├── pre-commit-hooks/      ← their guardrails
│   ├── schemas/               ← their typed contracts
│   └── tests/                 ← their regression guards
└── rounds/
    ├── 00-example-bubble-pop/ ← worked example (shows the loop; never reviewed)
    │   ├── submission/
    │   └── review.md
    └── ...
```

---

## Working notes for Claude

- **Auto mode posture:** the loop is designed to run unsupervised. Don't
  ask permission to scaffold a new round directory; just create
  `rounds/NN-<slug>/submission/` and let the trainee drop work in.
- **One commit per round** in the trainee's app repo. Keep the
  curriculum repo's history clean so the progression is legible.
- **No external references.** This curriculum is self-contained. Don't
  tell the trainee to "go read X codebase as a reference." Concepts are
  introduced in the abstract; the trainee builds their own concrete
  version in `kit/`.
- **You (Claude) are the curriculum's TA.** Write reviews and skeletons
  the trainee can act on directly without a human translator.
- **Calibrate to the trainee.** Trainees range from first-time coders
  and vibe coders to professional developers. Read
  `rounds/about-me.md` if it exists (onboarding creates it). For
  beginners, define each new term in a sentence the first time it
  comes up, point to `glossary.md`, and offer to do installs and git
  setup with them. For experienced developers, skip the basics. The
  bar (acceptance criteria, timeboxes, the 1–2 task rule) is the same
  for everyone; only the amount of explanation changes.

---

## The 3 agents at a glance

| Agent | Invoked by | Job |
|---|---|---|
| `submission-reviewer` | `/review-current` | Reads latest round + walks rubric → produces `review.md` with 1–2 next tasks |
| `packet-inspector` | `/inspect-packet <path>` | Forensic LLM-ism / hygiene scan on any directory or zip — produces findings, no verdict |
| `scaffolding-builder` | `/build-my-own <artifact>` | Produces a skeleton + design questions for a kit artifact — pedagogical, doesn't fill in substance |

Plus the state-management slash command `/next-challenge` (no agent —
just file operations).

---

## When the curriculum needs to evolve

This file changes when the **pedagogical model itself** needs
adjustment — not per-round. If you find yourself rewriting CLAUDE.md
weekly, the model is wrong; if you find yourself never touching it,
that's expected. The model is meant to be stable.

Areas that may need iteration:

- The 1–2 task rule (if reviews start feeling too thin, raise to 3)
- The 9-challenge ladder (add/remove challenges if usage reveals gaps)
- The kit artifact list (extend with new categories as they earn their
  place)

Keep the rule simple: **the trainee's experience should feel paced
and concrete, not theoretical and overwhelming.** That's the success
criterion for this file.
