# Self-guided Claude Code training

**This is the #1 skill my coworkers ask me to teach them.** So I turned
it into a free, self-paced course: Claude coaches you through nine
small builds, and you finish with your own toolkit and the know-how to
use it.

**[Download the course (.zip)](https://github.com/nukem7673/self-guided-claude-code-training/archive/refs/heads/main.zip)**
(no GitHub account needed), or click **Use this template** above to
get your own copy as a repo. Course page:
[nukem7673.github.io/self-guided-claude-code-training](https://nukem7673.github.io/self-guided-claude-code-training/)

---

## The 2-minute version

**A kit is no good if you don't understand how to use it.** If I
handed you a rocket ship, you couldn't fly it to Mars. You couldn't
even make it to the Moon. There's no shortage of AI coding kits out
there: prompt packs, agent files, config bundles. Hand one to someone
who doesn't understand it, and it sits unused or quietly makes a mess.

So let's not set you up for failure. This course doesn't hand you a
kit. It walks you through building your own, one piece at a time, on
small real apps:

1. **Build something small and ship it.** Challenge 01 is a 2-hour tap
   game a baby can play, live at a real URL that works on your phone.
2. **Claude reviews every round.** You get what worked, the single
   biggest gap, and at most two things to fix. Never a wall of
   feedback.
3. **Each round adds one tool to your kit:** a guardrail that blocks
   bad commits, your own slash command, your own specialized agent, a
   typed schema, a test that proves a bug can't come back.
4. **Graduate by building a new app using only your kit.** If your kit
   holds up, you understand it.

You finish with a kit you wrote and understand line by line, and the
habits to keep growing it on real projects.

---

## Who it's for

- **New to coding, or a vibe coder?** Start in the Claude desktop app.
  You don't need a terminal to begin. Claude checks your setup,
  explains new terms as they come up, and helps you install anything
  you need along the way. Hit a word you don't know? Check the
  [glossary](./glossary.md), or just ask Claude.
- **Experienced developer?** You'll move fast through the first
  rounds. Do them anyway; they're short. The payoff is challenges
  04–09: hooks, slash commands, agents, schemas, and regression tests
  you author yourself and carry into real work.
- **Somewhere in between?** That's most people. Claude asks how much
  coding you've done when you start, and pitches its explanations to
  match.

---

## Get started (5 minutes)

1. **Get the course.** [Download the ZIP](https://github.com/nukem7673/self-guided-claude-code-training/archive/refs/heads/main.zip)
   and unzip it, or click **Use this template** above.
2. **Open the folder in Claude Code.** In the Claude desktop app's
   Code tab, start a session with the course folder selected. (Or
   `cd` into it in a terminal and run `claude`.)
3. **Type:** `Read START-HERE.md and get me started.`

Claude takes it from there. Full setup notes are in
[`START-HERE.md`](./START-HERE.md).

---

## What you'll need

- **Claude Code**, in the Claude desktop app or the terminal. You need
  a Claude account with access to Claude Code (see
  [claude.com/pricing](https://claude.com/pricing) for which plans
  include it).
- **About 20 hours in total**, spread across nine timeboxed challenges
  of 1 to 4 hours each. Go at your own pace.
- **Free accounts:** GitHub, plus a free host for publishing your apps
  (GitHub Pages, Netlify, Vercel, or Cloudflare Pages).
- **Git** from the start and **Node.js** from challenge 07. Claude
  checks for both and helps you install them.

---

## The nine challenges

| # | Challenge | What you learn | What you add to your kit |
|---|---|---|---|
| 01 | Mobile-first tap app | Build, deploy, ship | (foundation round) |
| 02 | Polish the artifact | Git hygiene, a README that points to the live app | (foundation round) |
| 03 | Second tap app | Claude Code as a coding partner | A journal of what you learned |
| 04 | Your first guardrail | Pre-commit hooks | A hook that blocks oversized files |
| 05 | Plan before you build | Slash commands | Your own `/route` planning command |
| 06 | Your first agent | Specialized agents | Your own `frontend-developer` agent |
| 07 | Define a contract | Typed schemas | A schema that protects saved data |
| 08 | Catch a regression | Tests that prove a bug can't come back | A regression-proven test |
| 09 | Graduation | Build a new app using only your kit | Proof your kit works |

Full briefs are in [`CHALLENGES.md`](./CHALLENGES.md). Claude hands
them to you one at a time, and won't let you skip ahead.

---

## How a round works

Build it → put your work in `rounds/NN-<name>/submission/` → type
`/review-current` → Claude writes a review ending in one of three
signals: **Advance** (run `/next-challenge`), **Iterate** (fix one or
two things, then review again), or **Pause** (something worth talking
through first).

| Command | What it does |
|---|---|
| `/next-challenge` | Starts the next challenge (it won't let you skip ahead) |
| `/review-current` | Reviews your latest round and gives you 1–2 next tasks |
| `/inspect-packet <path>` | Quick scan of your work for problems before a formal review |
| `/build-my-own <artifact>` | A skeleton + design questions for a kit piece (challenges 04–08). You fill it in. |

Want to see a finished round first?
[`rounds/00-example-bubble-pop/`](./rounds/00-example-bubble-pop/) has
a real challenge-01 submission and its review.

---

## What's in this repo

```
self-guided-claude-code-training/
├── README.md            ← you are here
├── START-HERE.md        ← setup, then Claude onboards you
├── QUICKSTART.md        ← how the loop works
├── CHALLENGES.md        ← the nine challenges
├── GRADUATION.md        ← the finish line
├── rubric.md            ← what good looks like
├── glossary.md          ← plain-language definitions
├── CLAUDE.md            ← instructions for Claude (you can skip it)
├── .claude/             ← the course's agents and slash commands
├── kit/                 ← YOUR toolkit (you build this)
├── rounds/              ← one folder per challenge round
└── LICENSE
```

---

## License and commercial use

Free to take, share, and adapt for non-commercial use, including
learning at work, as long as you credit the original and link back
here. **Selling it, or including it in anything you charge for** (a
paid course, bootcamp, workshop, coaching program, or product),
**needs my OK first:** [open an issue titled "Commercial use"](https://github.com/nukem7673/self-guided-claude-code-training/issues/new?title=Commercial%20use)
and tell me what you have in mind.

What you build while taking the course is yours, including for
commercial use. Full terms are in [`LICENSE`](./LICENSE) (CC BY-NC 4.0,
plus an added permission for learning at work).

An independent course, not affiliated with or endorsed by Anthropic.
Claude and Claude Code are products of Anthropic.
