# Start here

This is a self-paced course for learning to work with Claude Code as a
coding partner: 9 short challenges, each one building on the last.
Claude reviews your work after every round and tells you what to fix
or when to move on. You finish with your own toolkit (a slash command,
an agent, a pre-commit hook, a schema, and a test) that you wrote and
can take to real projects.

---

## Get set up (about 5 minutes)

1. **Get your own copy of this course.** Any of these works:
   - **Download the ZIP (no GitHub account needed):**
     [self-guided-claude-code-training-main.zip](https://github.com/nukem7673/self-guided-claude-code-training/archive/refs/heads/main.zip).
     Unzip it and you'll get a folder called
     `self-guided-claude-code-training-main`.
   - **Use it as a template:** on GitHub, click "Use this template" →
     "Create a new repository", then clone your new repo. Your progress
     lives in your own repo.
   - **Clone it directly:**
     `git clone https://github.com/nukem7673/self-guided-claude-code-training.git`

   Put the folder somewhere you keep code (for example `~/code/`).
2. **Open a Claude Code session with that folder selected.** Never
   used a terminal? You don't need one. Use the desktop app.
   - **Desktop app:** go to the Code tab and start a new session with
     the course folder selected. Pick the course folder itself, not the
     folder above it. The course's commands live in a hidden `.claude`
     folder inside it, and Claude only loads them when this is the
     session's folder. (Finder hides folders that start with a dot.
     That's normal. Press Cmd+Shift+. if you want to see it.)
   - **Terminal:** `cd` into the folder and run `claude`.
3. **Type this to Claude:**

   > Read START-HERE.md and get me started.

That's it. Claude will check your setup, show you how a round works,
and hand you challenge 01.

---

## What you'll need along the way

- **Claude Code**, either in the Claude desktop app (the Code tab) or
  the command-line tool. Install steps for the command-line tool are in
  `QUICKSTART.md`. You need a Claude account with access to Claude
  Code (see https://claude.com/pricing for which plans include it).
  When the course
  says "run `claude`", desktop app users can read that as "open a Code
  session in this folder".
- **Git.** Claude will check whether you have it.
- **A GitHub account.** Challenge 02 has you put your app in a public
  repo.
- **A free static host for deploying** (GitHub Pages, Netlify, Vercel,
  or Cloudflare Pages). Challenge 01 requires a real URL that works on
  a phone. Pick one and don't shop around.
- **Node.js**, but not until challenges 07–08.

---

## How each round works

1. Read the challenge (Claude prints it when you run `/next-challenge`).
2. Build it. Respect the timebox. It's part of the exercise.
3. Put your work in `rounds/NN-<name>/submission/`.
4. Type `/review-current`. Claude writes a review with 1–2 next tasks
   and ends with one of three signals:
   - **Advance:** run `/next-challenge`.
   - **Iterate:** do the tasks, then `/review-current` again.
   - **Pause:** something came up that's worth talking through before
     you continue. Talk it over with a mentor or teammate if you have
     one, or ask Claude to talk it through with you.

| Command | What it does |
|---|---|
| `/next-challenge` | Starts the next challenge (it won't let you skip ahead) |
| `/review-current` | Reviews your latest round and gives you 1–2 next tasks |
| `/inspect-packet <path>` | Quick scan of your work for problems before a formal review |
| `/build-my-own <artifact>` | A skeleton + design questions for a toolkit piece (challenges 04–08). You fill it in. |

Worth knowing:

- `rounds/00-example-bubble-pop/` is a finished example round. It's
  there so you can see what a submission and review look like. It's
  not yours, and the commands ignore it.
- You can ask Claude "why" at any point, like "why does this challenge
  insist on a live URL?" That's what it's there for.
- Don't skip ahead, and don't edit the rubric or challenges to make
  your work pass. If a rule seems wrong, say so in your review file.

---

## For Claude: how to onboard a new trainee

When the trainee asks you to read this file and get them started:

1. **Check where you're running.** Make sure your working directory is
   this course folder, meaning `.claude/commands/review-current.md`
   exists relative to it. If it doesn't (for example, the trainee
   downloaded the course into a session opened somewhere else), find
   the course folder (the one containing `CHALLENGES.md` and
   `.claude/`), tell the trainee where it is, and ask them to start a
   new session with that folder selected. The course's slash commands
   and `CLAUDE.md` only load from the session's own folder. Stop there
   until they do.
2. **Welcome them in 2–3 sentences, then ask one question:** how much
   coding have they done? (None or just vibe coding / some / it's
   their job.) Save their answer, in their words, to
   `rounds/about-me.md` (create it; one or two lines is plenty) so
   every later session and review can pitch explanations to match. For
   beginners, define each new term in a sentence the first time it
   comes up and offer to handle installs with them. For experienced
   developers, skip the basics and keep it brisk. Either way, follow
   `CLAUDE.md`: progressive disclosure. Don't walk them through the
   whole architecture, the agents, or the rubric up front.
3. **Check prerequisites** with `git --version`, `gh --version`, and
   `node --version`. Report what's there and what's missing, and when
   each one is needed (git now, gh for challenge 02, node for 07). Ask
   before installing anything.
4. **Offer to track their progress in git.** If the folder isn't a
   repo yet (for example, they downloaded a ZIP), offer to run
   `git init` and make a first commit. Ask first.
5. **Show the loop with the worked example.** Summarize
   `rounds/00-example-bubble-pop/review.md` in a few lines: what was
   submitted, what the review praised, the single biggest gap, and how
   it ended. Make clear it's an example, not their work.
6. **Have the trainee type `/next-challenge` themselves.** Don't run it
   for them. It's their first slash command, and the course is about
   them driving the tool. On a fresh checkout it creates
   `rounds/01-<slug>/`, marks challenge 01 started, and prints the
   brief.
7. **Before they start building,** remind them of three things: the
   2-hour timebox, that "done" means a live URL that works on a phone,
   and that they should put their work in the new `submission/` folder
   and run `/review-current` when they think they're done.

After that, follow `CLAUDE.md`. You're the course's TA.
