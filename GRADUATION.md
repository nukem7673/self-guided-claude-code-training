# Graduation — the soft-cap milestone

You've graduated when you have, in `kit/`, a working scaffolding kit
that you understand line-by-line and have **used in anger** on a real
app. Graduation is the minimum bar, not the ceiling. The kit is
extensible — add more agents, more hooks, more schemas, more tests
over time. The curriculum ends; the kit doesn't.

The bar is competence, not authorship-policing. Use Claude Code as
much as you like along the way. The real test is challenge 09: build
something new under time pressure using your kit. If your kit holds
up there, you understand it well enough.

---

## The checklist

You're done when ALL of these are true. Self-verify before declaring
graduation; rerun `/review-current` on challenge 09 to confirm.

### Kit artifacts

- [ ] `kit/journal.md` — your reflection on working with Claude Code
      (challenge 03)
- [ ] `kit/pre-commit-hooks/check-file-size.sh` — your first guardrail
      (challenge 04)
- [ ] `kit/.claude/commands/route.md` — your first slash command
      (challenge 05)
- [ ] `kit/.claude/agents/frontend-developer.md` — your first specialized
      agent (challenge 06)
- [ ] `kit/schemas/<name>.ts` (or `.py`) — your first typed contract
      (challenge 07)
- [ ] `kit/tests/<name>.spec.ts` — your first regression-proven test
      (challenge 08)

### Quality bar (per artifact)

- [ ] Each kit file has a header comment naming what it does and why
- [ ] Each kit file works — verified by you, in a real app, not just
      a unit test
- [ ] You can explain every line if asked. If you can't, the artifact
      didn't earn its place yet.

### Graduation app (challenge 09)

- [ ] You built a new small app from scratch using **only** your own
      kit
- [ ] You used your `/route` to plan
- [ ] You invoked your `frontend-developer` agent at least once
- [ ] You used at least one of your pre-commit hooks
- [ ] You used at least one of your schemas
- [ ] You wrote at least one regression-proven test
- [ ] The app is deployed to a real URL
- [ ] `/review-current` on challenge 09 returned `**Advance:**` on the
      first iteration (no second pass needed)

---

## What "graduation" means in practice

You can now:

1. **Drop into a new project** (yours or someone else's) and recognize
   the load-bearing scaffolding pieces immediately — because you've
   built one of each in miniature.
2. **Read someone else's 700-line CLAUDE.md** and have hooks (literal
   and mental) to hang each concept on.
3. **Stand up a new agent, hook, schema, or slash command** in under
   an hour because the muscle is there.
4. **Recognize the failure modes** of LLM-assisted development
   (monolithic files, contract drift, missing regression guards,
   gold-plating) and have your own kit of countermeasures.

This is the actual deliverable. The 9 challenges were the means.

---

## What "soft-cap" means

There's no ceiling. After graduation, the kit grows:

- New agent every time you specialize work for a new domain
  (`backend-developer`, `playwright-tester`, `data-analyst`, etc.)
- New hook every time you find a class of mistake you'd rather catch
  automatically
- New schema every time a shape crosses a layer boundary in a new
  project
- New regression test every time you fix a real bug

The curriculum is the floor. The kit is the floor plus everything
you'll add on top for as long as you write software.

---

## When to declare graduation

After `/review-current` on challenge 09 returns `**Advance:**` cleanly.

There is no ceremony. You write `GRADUATED.md` at the top level with:

- The date
- A link to your challenge-09 deployed URL
- A one-paragraph reflection on what changed in how you work compared
  to before challenge 01

Then ping whoever sponsored your onboarding (if anyone), or just
commit and move on. Either way, you're done with this curriculum.

---

## After graduation

Some options:

- **Apply the kit to a real project.** Adapt your agents, hooks, and
  schemas for whatever you're actually building.
- **Onboard the next person.** This curriculum is designed to be reused.
  If a teammate is new, point them at `QUICKSTART.md`. The loop is
  self-driving.
- **Extend the curriculum.** If you find a concept missing
  (observability? CI/CD? auth?), propose a new challenge. The
  curriculum should grow with the team's needs.
- **Forget the curriculum existed.** That's the best outcome — the
  scaffolding is now just how you work.
