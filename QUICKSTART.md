# Quickstart — how to use this repo

A self-driving curriculum. You work through challenges at your own
pace, self-review using a built-in reviewer, and advance when you're
ready.

---

## The loop

```
   ┌─────────────────────────────────────────────────┐
   │ 1. Read the next challenge in CHALLENGES.md     │
   │ 2. Build it (timebox enforced by you)           │
   │ 3. Drop your work into rounds/NN-<slug>/        │
   │       submission/                               │
   │ 4. (Optional) /inspect-packet to find LLM-isms  │
   │    you can fix before formal review             │
   │ 5. Run `claude` then `/review-current`          │
   │ 6. Read the review                              │
   │    - **Iterate:** fix the gaps, repeat from 4   │
   │    - **Advance:** run `/next-challenge`         │
   │    - **Pause:** talk it through, then continue  │
   │ 7. Some challenges require you to author a kit  │
   │    artifact (hook, agent, schema, test).        │
   │    Use /build-my-own <artifact> for a skeleton  │
   │    + design questions. You fill in the substance.│
   └─────────────────────────────────────────────────┘
```

Repeat until graduation (see `GRADUATION.md`).

---

## Prerequisites

- **Claude Code** installed:
  - macOS / Linux / WSL: `curl -fsSL https://claude.ai/install.sh | bash`
  - Windows PowerShell: `irm https://claude.ai/install.ps1 | iex`
  - Or via Homebrew: `brew install --cask claude-code`
  - Latest install docs: https://code.claude.com/docs/en/overview
- **Git** (Claude checks for it and helps you install it if needed)
- Whatever language tooling each challenge calls for. Challenges 07–08
  introduce Node + Vite + Zod + Playwright; earlier challenges are
  vanilla HTML/JS.

---

## First time

1. `cd /path/to/self-guided-claude-code-training/`
2. `cat CHALLENGES.md` — read the quick-map table. Start at challenge
   01 (or wherever you're at).
3. `cat rounds/00-example-bubble-pop/review.md` — see how a review
   looks; the `00-example-*` directory is a worked example you can
   reference. Your own challenge-01 work goes in `rounds/01-<slug>/`.
4. `cat GRADUATION.md` — see what "done" means before you start.

---

## The four slash commands

Inside Claude Code (`claude` in your terminal, this repo as cwd):

| Command | What it does |
|---|---|
| `/review-current` | Reviews your latest round against the challenge's acceptance criteria + the rubric. Writes `rounds/<latest>/review.md` with 1–2 next tasks. |
| `/inspect-packet <path>` | Forensic scan of any directory or zip. Surfaces LLM-isms, hygiene gaps, brief-compliance signals. No verdict — just findings. |
| `/build-my-own <artifact>` | Produces a skeleton kit artifact (pre-commit hook, slash command, agent definition, schema, regression test) + design questions. You write the substance. |
| `/next-challenge` | Advances to the next challenge after the previous one returns `**Advance:**`. Refuses to skip ahead. |

---

## When you're stuck

- **Re-read the challenge brief.** The acceptance criteria are
  intentionally specific. If something feels arbitrary, the rubric
  (`rubric.md`) explains *why*.
- **Read the previous round's review.** If a gap keeps recurring, the
  curriculum will eventually call it out — but you can just address it.
- **Ask the reviewer.** Inside Claude Code:
  "I'm stuck on X — why does this challenge insist on Y?"
- **Use `/inspect-packet` mid-round.** Don't wait for formal review;
  scan your own work and fix the obvious gaps.

---

## What this curriculum is teaching you

By the end (challenge 09), you will have used AND AUTHORED:

- Claude Code as a coding partner (not autocomplete)
- A slash command — your own `/route`
- A specialized agent — your own `frontend-developer`
- Pre-commit hooks — your own guardrails
- Typed schemas — your own contracts
- Regression tests — your own evidence the bug can't quietly return

Production codebases use these patterns at scale. You'll be able to
read other teams' scaffolding with context. Without this ramp, that
scaffolding reads as a wall of jargon.

---

## Anti-patterns

- **Skipping ahead.** Each challenge introduces ONE new concept. If
  one feels too easy, do it anyway and use the saved time for the
  next.
- **Hand-writing everything in challenge 03+.** The brief says use
  Claude Code. If you find yourself typing every line, stop and ask
  Claude. The point is learning to drive the tool.
- **Adding features the brief didn't ask for.** Gold-plating delays
  shipping and signals you're not honoring the timebox.
- **Shipping a kit artifact you can't explain line-by-line.** Use
  Claude Code however you like to draft it, then read it back to
  yourself. If anything in there is opaque, you didn't earn it yet —
  challenge 09 will surface that gap under time pressure.
  `scaffolding-builder` is Socratic for this reason: skeleton +
  questions, not a finished artifact.
- **Editing the rubric or challenges to make your work pass.** If a
  rule doesn't fit, note it in the round's `review.md`. The rubric is
  allowed to be wrong, but only if you say where and why.

---

## How to share this with someone else later

This repo is designed to be self-contained. Point a new trainee at
this README; they start at challenge 01 and follow the loop. Each
round leaves a paper trail (`review.md`) of where they were and what
landed. The kit they graduate with is portable.

If you extend the curriculum (new challenge, new kit category), update
`CHALLENGES.md` + `GRADUATION.md` and the new round inherits the
existing loop.
