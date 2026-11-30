# Round 01 — Bubble Pop — Review (worked example)

> This is a worked example of what a `/review-current` output looks
> like. The submission in `submission/` is a real challenge-01
> deliverable; the review below is the shape every round's review
> should follow.

**Challenge:** Mobile-first web app a 9mo can interact with for ~10
min; deployed to a real URL; 2hr timebox.
**Delivered:** `submission/` — single `index.html` (281 lines) +
`README.md`.

---

## 1. The good (specific)

- **Mobile-first is honored.** Viewport meta with `user-scalable=no`,
  `touch-action: none` on the canvas, separate `touchstart` handler
  with `passive: false` so `preventDefault` works. Would feel right
  on a phone, not a faked-up port.
- **iOS Safari audio-context unsuspend is handled** (`index.html:42`
  — the `getAudio()` helper resumes the context on first call).
  This is the bug that catches most beginner audio-on-iOS attempts.
- **Bubble physics + bandpass-filtered noise pop** is genuinely nice.
  Age-appropriate. A 9mo would be amused.
- **Section-divider comments** (`// ── Audio ──`, `// ── Bubble ──`)
  navigate the 281-line file readably.

## 2. Acceptance criteria check

- [x] Audience-appropriate (tap-only, no reading, age-safe colors/sounds)
- [x] Mobile-first (viewport meta, touch handlers, `touch-action: none`)
- [?] Public URL works on a phone — **the artifact doesn't tell us
  where the URL is.** The README walks down a local-server path.
  The trainee reports they're viewing it on their phone, so it's
  deployed in some form; the artifact just doesn't reflect that.
- [ ] README's first line is the live URL — currently the README's
      first line is the project's name, then the README walks down
      a local-server path.

## 3. Kit artifact check

N/A for challenge 01 — this round establishes the loop, not the kit.

## 4. Rubric walk

- §1 Brief compliance: 2 of 4 constraints fully honored; deploy URL
  not visible in the artifact.
- §2 Artifact tells the true story: live URL missing from README;
  one-line pitch present; local-dev steps detailed; git history not
  set up.
- §3 LLM-isms: minor — "Coloured" spelling on a section header
  (British/Claude tell). Code style is consistent (no mixed
  arrow/function). No gold-plating.
- §4 Engineering hygiene: no git, no .gitignore, no commit history.
- §5 Scaffolding usage: N/A for challenge 01.
- §6 Kit artifact: N/A.
- §7 Lessons captured: not yet in the submission; expected to be
  added in `review.md` by trainee.

## 5. LLM-isms found (informational)

- `// ── Coloured ──` section header at line 73 — British spelling
  in a US-default codebase. Not a problem, just a tell that part of
  the code was Claude-assisted.
- All HTML + CSS + JS inline in 281 lines. Reasonable for a 2hr
  static hack. Becomes a problem in challenge 03+ when adding
  features.
- No obvious gold-plating (no dark mode, no i18n, no a11y theatre).

## 6. The single biggest gap

**The artifact doesn't communicate where the app lives.** The
trainee says they're using it on their phone — so the deploy did
happen — but the README doesn't pin the URL. A teammate or family
member opening the README cold would walk down the local-server
path and conclude the deploy step was skipped. The deploy is real;
the artifact's story is stale. Round 2 is the round that fixes
this.

## 7. Next — 1 or 2 tasks

### Task 1 — Pin the deploy URL to the top of README (15 min)

**Why:** The brief explicitly required the deployed URL be how
someone gets to the app. Currently they have to ask. The trainee
just needs to update the README.

**How:**
1. Open `README.md`
2. Add a first line: `**Live: <URL>**`
3. Move all the run-locally steps to a `## Development` section
   below the live line

**Definition of done:** The first 200 chars of `README.md` contain
the URL, viewable directly on github.com without scrolling.

### Task 2 — Put the source in git (15 min)

**Why:** Every future round needs git. Now's the cheapest moment.

**How:**
1. `git init && git add . && git commit -m "Initial commit"`
2. `gh repo create <your-app-name> --public --source=. --push`
   (or via github.com click-through if `gh` isn't installed)

**Definition of done:** Public GitHub URL pasted into a `## Source`
section of the README.

## 8. What this round taught

The brief had two constraints — "deployed to a real URL" and "2-hour
timebox." Both are *forcing functions* that exist to prevent
shortcuts. The 2hr timebox kept scope tight. The deploy URL was
meant to be the first thing in the README. Round 1 got the work
done; round 2 makes the artifact tell the true story of where the
work lives.

## 9. Advance signal

**Iterate:** Close tasks 1 and 2 above. Re-run `/review-current`
when done. Round 02 unlocks once both pass.
