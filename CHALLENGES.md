# Challenges — the curriculum

Each challenge is a self-contained brief. Work it, self-review using
`rubric.md` (or `/review-current` inside Claude Code), iterate until the
acceptance criteria pass, then advance with `/next-challenge`.

**The ladder is not about apps — it's about the kit you graduate with.**
Every challenge produces an artifact that lands in `kit/` (your own
agents, hooks, schemas, slash commands). At the end you have a working
scaffolding kit *you authored*, not just exposure to someone else's. See
`GRADUATION.md` for the soft-cap milestone.

---

## Quick map

| # | Title | Concept introduced | Kit artifact | Status |
|---|---|---|---|---|
| 01 | Mobile-first tap app | Build → deploy → ship the artifact | — (foundation only) | ready |
| 02 | Polish the artifact | Git hygiene, README as live-URL pointer | — | locked |
| 03 | Second tap app | Claude Code as a coding partner | `kit/journal.md` (first reflection) | locked |
| 04 | Add your first guardrail | Pre-commit hooks | `kit/pre-commit-hooks/check-file-size.sh` | locked |
| 05 | Plan-before-build | Slash commands as task-shape selectors | `kit/.claude/commands/route.md` | locked |
| 06 | Author your first agent | Specialized agents | `kit/.claude/agents/frontend-developer.md` | locked |
| 07 | Define a contract | Typed schemas as canonical source-of-truth | `kit/schemas/<your-schema>.ts` | locked |
| 08 | Catch a regression | Tests as evidence the bug *can't quietly come back* | `kit/tests/<your-test>.spec.ts` | locked |
| 09 | Graduation | Build a new small app using ONLY your own kit | Pass your own rubric on first try | locked |

"Locked" doesn't mean technical lock — it means the ladder is designed
so each piece lands when you have a concrete need for it. Don't skip
ahead.

A worked-example round lives at `rounds/00-example-bubble-pop/` for
reference. Your own work starts at `rounds/01-<your-slug>/`.

---

## Challenge 01 — Mobile-first tap app

**Concept introduced:** ship something a real user can use.
**Time budget:** 2 hours.
**Kit artifact:** none (this round establishes the loop, not the kit).

**Brief:** Build a mobile-first web app a 9-month-old can interact with
for ~10 minutes without an adult having to do anything. Some
tap-makes-thing-happen experience (bouncing shapes, animal sounds,
popping bubbles — your call).

**Constraints:**
- 2-hour timebox. Hard stop.
- Deployed to a real URL. Anyone with the link should be able to open it
  on their phone right now, without you doing anything.
- Any static host works — Vercel, GitHub Pages, Netlify, Cloudflare
  Pages. Pick the first one whose docs you can scan in 5 minutes; don't
  shop around. The deploy is a forcing function, not a research project.

**Acceptance criteria:**
- [ ] Audience-appropriate (tap-only, no reading, age-safe colors/sounds)
- [ ] Mobile-first (viewport meta, touch handlers, `touch-action: none`)
- [ ] Public URL works on a phone
- [ ] README's first line is the live URL — not local-server instructions

**Stretch criteria:**
- Source is in git
- README has a `## Development` section *below* the live URL

**Next:** Challenge 02 unlocks once all acceptance criteria pass.

---

## Challenge 02 — Polish the artifact

**Concept introduced:** the artifact (README, git, URL) is part of the
deliverable, not paperwork around it.
**Time budget:** 1 hour.
**Kit artifact:** none.

**Brief:** Take what you built in challenge 01 and close the loops:

1. Pin the live URL at the top of `README.md` — first thing readers see.
2. Make sure the source is in a public git repo (`gh repo create
   <name> --public --source=. --push` if it's not).
3. Add a `## Development` section to the README for run-locally steps.

**Constraints:**
- 1 hour, hard stop.
- Do not add features. Do not refactor. Hygiene only.

**Acceptance criteria:**
- [ ] README opens with the live URL
- [ ] Source is on GitHub (or equivalent), public, with sensible commits
- [ ] Local-dev steps still present but below the live URL

**What this teaches:** every constraint in your original brief was a
*forcing function*. The deliverable communicates the brief's outcome.
A README full of run-locally steps with no live URL is a confession the
deploy step was the hardest part — and you skipped it.

**Next:** Challenge 03.

---

## Challenge 03 — Second tap app

**Concept introduced:** **Claude Code** as a coding partner — not an
autocomplete, not a search engine. A collaborator that needs context.
**Time budget:** 2 hours.
**Kit artifact:** `kit/journal.md` — your first reflection on working
with Claude.

**Brief:** Build a second mobile-first app for the same audience.
Different mechanic from challenge 01. (If challenge 01 was bubbles, do
animal sounds. If it was animal sounds, do shapes. Be specific.)

**Constraints:**
- 2-hour timebox.
- Deployed to a real URL.
- **You must use Claude Code (`claude` in your terminal) for at least
  half the actual code-writing time.** Don't hand-write the whole thing.
- Save a `journal.md` to `kit/journal.md` answering: *what did Claude do
  better than you expected? what did it do worse? what would you tell a
  teammate about working with it that you didn't know yesterday?*

**Acceptance criteria:**
- [ ] Public URL works on a phone
- [ ] `kit/journal.md` has at least 5 honest sentences answering the
      three questions
- [ ] Run `/review-current` — clean pass

**Stretch:**
- Pre-load any audio assets so the first tap is instant
- A subtle "this is the previous item" lockout to prevent repeats

**What this teaches:** Claude Code is a tool you *drive*, not one you
delegate to. The journal is the first artifact of you developing your
own theory of how to work with it.

**Next:** Challenge 04.

---

## Challenge 04 — Add your first guardrail

**Concept introduced:** **pre-commit hooks** as safety nets — the
codebase enforcing its own architecture when humans (or LLMs) forget.
**Time budget:** 1 hour.
**Kit artifact:** `kit/pre-commit-hooks/check-file-size.sh` — your own
hook, written by you, that you understand.

**Brief:** Go to your challenge-03 repo. Add a pre-commit hook that
**rejects any commit if an HTML or JS file exceeds 400 lines.** When
it's working, drop it into `kit/pre-commit-hooks/` so future projects
can pull it in.

**Constraints:**
- 1 hour.
- The hook must actually block commits. Test it by deliberately writing
  a 401-line file and trying to commit. Should fail. Revert. Try a
  normal change. Should pass.
- Aim for a hook you understand line-by-line, because in challenge 09
  you'll need to extend or replace it from scratch. Use Claude Code
  however you like to get there.

**Acceptance criteria:**
- [ ] `.pre-commit-config.yaml` exists with a `check-file-size` hook
- [ ] Hook is installed (`pre-commit install` has been run)
- [ ] Deliberate-overflow test: a fake 401-line file is blocked at commit
      time — capture the failure message in `rounds/04/proof.md`
- [ ] Real commit still works after the test
- [ ] `kit/pre-commit-hooks/check-file-size.sh` exists with a header
      comment explaining what it does and why

**What this teaches:** a guardrail you wrote is one you understand.
Most production codebases have dozens of these — each one prevents a
specific class of mistake someone made before. Yours is the start of a
collection.

**Next:** Challenge 05.

---

## Challenge 05 — Plan-before-build

**Concept introduced:** **slash commands** as task-shape selectors. The
contract-first habit.
**Time budget:** 3 hours.
**Kit artifact:** `kit/.claude/commands/route.md` — your own routing
slash command.

**Brief:** Add a "favorites" feature to challenge 03. Tapping a heart
icon saves the current item to a favorites list. A second view shows
favorites in a scrollable grid. State persists across page reloads.

**Constraints:**
- 3 hours.
- **Before coding**, author your own `/route` slash command in
  `kit/.claude/commands/route.md`. It should: (a) take a task
  description, (b) classify it (new feature / bug fix / refactor / docs
  / hygiene), (c) output a numbered plan, (d) name which agents or
  tools you'd reach for. Test it on this challenge's task itself.
- Save the output of running your `/route` on this challenge into
  `rounds/05/route-plan.md`. Follow the plan.

**Acceptance criteria:**
- [ ] `kit/.claude/commands/route.md` exists, is invokable, produces
      structured output
- [ ] `rounds/05/route-plan.md` shows the plan your command produced
- [ ] Implementation follows the plan (or `review.md` documents why
      you deviated)
- [ ] Favorites persist across hard reload
- [ ] Favorites view scrolls on mobile

**What this teaches:** a slash command is a *frozen prompt* — the work
of defining how-to-think-about-a-task lives in the command, not in
every chat. Yours is the first one you own.

**Note on the file shape:** as of 2026, Claude Code treats
`.claude/commands/<name>.md` and `.claude/skills/<name>/SKILL.md` as
equivalent — both create `/<name>` with the same frontmatter spec.
Stick with the single-file `commands/` form for this round. If your
command later needs a bundled template, helper script, or example
output, that's when you move it to `skills/<name>/` (a directory with
`SKILL.md` plus supporting files). The slash command name doesn't
change.

**Next:** Challenge 06.

---

## Challenge 06 — Author your first agent

**Concept introduced:** **specialized agents** with their own prompts,
stop criteria, and forbidden patterns.
**Time budget:** 3 hours.
**Kit artifact:** `kit/.claude/agents/frontend-developer.md` — your own
front-end developer agent.

**Brief:** Add an "animal trivia" overlay to challenge 03. On each tap,
a short caption appears alongside the animal (e.g., "elephants can
swim!"). Captions read out via the Web Speech API.

**Constraints:**
- 3 hours.
- **Put `kit/.claude/agents/frontend-developer.md` in place before
  coding.** The agent should have: a `name`, a `description`, a
  `model`, a `maxTurns` budget, stop criteria, allowed/forbidden
  patterns for YOUR stack (vanilla JS, mobile-first, no React, etc.).
  The goal is that you can re-derive it from a blank file in
  challenge 09 — so make sure every choice in there is one you can
  defend.
- **Invoke your agent via the `Task` tool** to do at least half the
  implementation. Save what it produced as `rounds/06/agent-output.md`.

**Acceptance criteria:**
- [ ] `kit/.claude/agents/frontend-developer.md` exists with proper
      YAML frontmatter and stop criteria
- [ ] `rounds/06/agent-output.md` proves you invoked it (not just
      `/route` recommendation)
- [ ] Captions appear on tap and read aloud via TTS
- [ ] At least 5 trivia items, no immediate repeats
- [ ] Run `/review-current` — clean

**What this teaches:** an agent is a *frozen role* — the work of
defining how-this-kind-of-engineer-thinks lives in the agent file. The
art is picking the right one for the task. Yours is the first.

**Next:** Challenge 07.

---

## Challenge 07 — Define a contract

**Concept introduced:** **typed schema** as the single canonical source
of truth — defined once, validated at every boundary.
**Time budget:** 3 hours.
**Kit artifact:** `kit/schemas/settings.ts` (or `.py`) — your first
typed schema.

**Brief:** Add a "parent settings" pane to your app. Parent can set:
- Child's name (used in occasional friendly speech)
- Max sound volume (0–1)
- Lock to a chosen subset of items
- Daily play-time budget (minutes; soft warning, no hard cutoff)

Settings persist. **Define the schema with Zod** (TS) or **Pydantic**
(Python) — not an unchecked `any`.

**Constraints:**
- 3 hours.
- Install Zod (`npm install zod`) or Pydantic. If you don't have a
  build setup yet, this is the round where you add one (Vite is the
  easy choice — `npm create vite@latest`).
- The schema lives in ONE file. All reads/writes go through it.
- Invalid stored data falls back to defaults — corrupted localStorage
  doesn't crash the app.

**Acceptance criteria:**
- [ ] `kit/schemas/settings.ts` (or `.py`) exists with the canonical
      schema
- [ ] App reads/writes settings through this schema only — no direct
      JSON.parse on raw localStorage anywhere else
- [ ] Settings UI works on a phone
- [ ] Corrupted-localStorage test: manually write invalid JSON to the
      key in DevTools, reload — app falls back to defaults, doesn't
      crash. Record in `rounds/07/recovery-test.md`.

**What this teaches:** every production bug at scale traces to contract
drift. "Defined once, validated everywhere" is the structural fix.
Yours is the first contract you own.

**Next:** Challenge 08.

---

## Challenge 08 — Catch a regression

**Concept introduced:** **tests as regression guards** — evidence the
bug *cannot quietly come back*.
**Time budget:** 2 hours.
**Kit artifact:** `kit/tests/<your-test>.spec.ts` — your first
regression-proven test.

**Brief:** Write a Playwright test that:
1. Loads your latest deployed app
2. Performs the core interaction (tap → expect sound or visual feedback)
3. **Then deliberately introduce a bug** (remove the tap handler, break
   audio init). Re-run the test. It must fail.
4. Revert the bug. Re-run. It must pass.

Capture both states as screenshots in `rounds/08/proof/`.

**Constraints:**
- 2 hours.
- The introduce-bug → watch-fail → revert cycle *is the point*.
- The test asserts **observable behavior** (sound played, element
  appeared), not implementation detail (a function was called).

**Acceptance criteria:**
- [ ] Playwright installed and the test runs locally
- [ ] `proof/passing.png` from the clean run
- [ ] `proof/failing.png` from the deliberately-broken run
- [ ] Test runs against the deployed URL, not just localhost
- [ ] `kit/tests/<your-test>.spec.ts` is the regression-proven version

**What this teaches:** a passing test proves the test exists. A test
that would have *caught the bug* is the only kind that matters.

**Next:** Challenge 09 — Graduation.

---

## Challenge 09 — Graduation

**Concept introduced:** using only your own kit.
**Time budget:** 4 hours.
**Kit artifact:** none — the graduation IS the artifact.

**Brief:** Build a new small app from scratch using **only your own
kit**. The app's domain is your choice (focus timer, shopping list,
habit tracker — keep it small).

**Pick the domain in 60 seconds.** Take the first idea that fits "a
single screen, one job, one user." Don't deliberate. The point of the
challenge is exercising the kit, not picking a clever product.

**Constraints:**
- 4 hours.
- Use your own `/route` to plan.
- Use your own `frontend-developer` agent for implementation.
- Use your own pre-commit hook(s).
- Use your own schema for any persisted state.
- Write your own regression test.
- Deploy to a real URL.
- Self-review with `/review-current`. If it returns `**Advance:**` on
  first iteration, you've graduated.

**Acceptance criteria:**
- [ ] Deployed URL works
- [ ] `route-plan.md`, schema, hooks, agent invocation all visible
- [ ] `/review-current` returns `**Advance:**` cleanly (no iteration
      round needed)
- [ ] `kit/` artifacts were *all* used (none orphaned)

**What this teaches:** the kit isn't theoretical anymore. You wrote
it, you used it, you shipped a working app with it. Welcome to the
other side.

**Soft cap:** graduation is the minimum bar. The kit is extensible —
add more agents, more hooks, more schemas, more tests over time. The
curriculum ends; the kit doesn't.

---

## What you've learned by the end

- A brief → an artifact → a live URL → a polished README is one loop
- Claude Code is a partner, not autocomplete
- Slash commands are frozen prompts you can author
- Specialized agents are frozen roles you can author
- Pre-commit hooks are guardrails you can author
- Schemas are contracts you can author
- Tests are evidence-of-non-regression you can author
- You don't need someone else's scaffolding — you can build your own

See `GRADUATION.md` for the soft-cap definition.
