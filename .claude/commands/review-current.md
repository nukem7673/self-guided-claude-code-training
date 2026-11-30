# /review-current

Review your latest round submission against the challenge spec and the
shared rubric. Produces `rounds/<latest>/review.md` with 1–2 next tasks.

## What this does

1. Reads `CHALLENGES.md` to find the latest round you're working on.
2. Reads `rubric.md` for the shared review framework.
3. Inspects `rounds/<latest>/submission/` and any related artifacts
   (`route-plan.md`, `contract.md`, etc.).
4. Invokes the `submission-reviewer` agent to produce a structured review.

## When to run

- Right after you think you've finished a challenge round.
- After iterating on tasks from a prior review, to check if the gaps
  closed.
- Any time you want a second opinion on whether you're ready to advance.

## How to invoke

In your terminal, inside `self-guided-claude-code-training/`:

```
claude
```

Then in the Claude Code prompt:

```
/review-current
```

You'll get back a review file at `rounds/<latest>/review.md`.

## What you'll get

A review with these sections:

1. **The good** — what worked, with specifics
2. **Acceptance criteria check** — for the challenge's stated criteria
3. **Rubric walk** — sections 1–6 of `rubric.md`
4. **LLM-isms found** — informational
5. **The single biggest gap**
6. **Round N+1 — 1 or 2 next tasks (max 2)**
7. **What this round taught**
8. **Advance / Iterate / Pause-and-check-in signal**

## Instructions to the LLM

When `/review-current` is invoked:

1. Use the `Task` tool to invoke the `submission-reviewer` agent.
2. Pass the agent zero arguments — the agent reads the latest round
   from disk itself. It will ignore `rounds/00-example-*/` (that's a
   worked example for reference, not work to review).
3. Wait for the agent to finish. Report the resulting review file
   path and the 1–2 next tasks.
4. Do not write the review yourself — that's the agent's job.

If the only round directory present is the `00-example-*` example,
tell the trainee "create `rounds/01-<your-slug>/submission/`, drop
your challenge-01 work in, and run me again."
