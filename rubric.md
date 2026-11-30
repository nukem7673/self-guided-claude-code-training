# Rubric — what good looks like

A reusable checklist. Each challenge references this. Self-review by
walking the list; or invoke `/review-current` inside Claude Code and
the `submission-reviewer` agent will walk it for you.

Score honestly. **A failing item is a learning opportunity, not a
mistake.** The point is to surface it, not avoid it.

---

## 1. Brief compliance

For each constraint in the challenge brief, answer:

- [ ] The constraint was honored as written, OR
- [ ] The constraint was honored in spirit but adapted, AND I wrote
      *one sentence* in the round's `review.md` explaining why
- [ ] If neither — note the gap

**Common gaps:**
- "Deployed to a real URL" but README only documents local server
- "2-hour timebox" but the work took 6 hours (no shame — say so)
- "Use Claude Code" but the artifact is hand-written
- "Author a kit artifact" but `kit/<artifact>` is missing

---

## 2. The artifact tells the true story

When a teammate / future-you opens the deliverable cold, do they find:

- [ ] **The live URL** in the first 200 chars of the README
- [ ] **A one-line pitch** so they know what the app does
- [ ] **How to run it locally** (under a `## Development` header)
- [ ] **The git history** — if there's no `.git`, that's a gap

---

## 3. LLM-isms (signals)

Most of these aren't *wrong* — they're tells. Note them honestly so
you develop the eye:

- [ ] **Monolithic file** — single >400-line HTML/JS. Fine for early
      rounds; becomes a problem when adding features.
- [ ] **British spelling** in a US codebase ("Coloured", "behaviour",
      "centre") — usually an LLM tell. Notice.
- [ ] **GPT/Claude-style section dividers** (`// ── Section ──` with
      em-dashes, heavy comment headers).
- [ ] **Aspirational README** — claims features the code doesn't
      have, or vice versa.
- [ ] **Pre-packaged "production-ready" features** the brief didn't
      ask for: dark mode, i18n, accessibility audit, CI matrix.
      Did you need it? If not, it's gold-plating.
- [ ] **Inconsistent style** — half arrow functions, half `function`.
      Suggests pasted-from-multiple-prompts.

For each ✓: write one line in `review.md` explaining whether it
matters here or not.

---

## 4. Engineering hygiene

- [ ] Source is in git
- [ ] `.gitignore` exists (even one line for `.DS_Store` / `node_modules/`)
- [ ] Commit messages describe the change, not "initial" or "wip"
- [ ] No secrets, API keys, or `.env` files committed
- [ ] If you used a build tool, a fresh clone + install + build works
- [ ] No dead code paths the brief doesn't justify

---

## 5. Scaffolding usage (Claude Code, slash commands, agents)

For challenges 03+:

- [ ] **Which slash commands did you use?** List them in `review.md`.
- [ ] **Which agents did you invoke (via the Task tool)?** List them.
- [ ] **Did `/route` (your own, by challenge 05+) recommend something
      you didn't follow?** Write down why — that's where you'll find
      the gap between the tool's recommendation and your habits.
- [ ] **Is there a place in your work where you should have reached
      for an agent but didn't?** (e.g., complex front-end refactor —
      your `frontend-developer` exists for this by challenge 06.)

---

## 6. Kit artifact (challenges 03+)

If the challenge requires a kit artifact:

- [ ] The artifact exists at the correct `kit/` path
- [ ] It has a header comment explaining what + why
- [ ] You can explain every line if asked — no parts you'd need to
      re-derive from scratch
- [ ] You used it on a real task in this round (not just stub'd it)
- [ ] It will be reusable in future rounds without modification

---

## 7. Lessons captured

End every round with this section in `review.md`:

```markdown
## Lessons

1. <one thing that surprised you>
2. <one thing that took longer than expected>
3. <one thing you'll do differently next round>
```

If you can't fill in all three, you didn't pause long enough at the
end. Pause.

---

## How to use this rubric

**Manual mode (every challenge):** copy this list into the round's
`review.md` and walk it.

**Assisted mode (any challenge):** open Claude Code (`claude` in
your terminal) in this repo. Run:

```
/review-current
```

The `submission-reviewer` agent will compare your latest round
against this rubric and produce a structured review with 1–2 next
tasks. You can then iterate or move on.

**The rubric is intentionally short.** If a check doesn't make sense
for a given challenge, skip it and say so. The goal is signal, not
checkbox-collection.
