# Glossary — terms used in the curriculum

Short reference for terms you'll encounter. One paragraph each. Update
this when a new term comes up in a review. Don't see a word here? Ask
Claude: "what does X mean?"

---

## The basics

**Terminal** — *a text window where you type commands instead of
clicking.*
On a Mac it's the Terminal app; on Windows, PowerShell. You don't need
it to start this course (the Claude desktop app is enough), and Claude
can run most commands for you.

**Repo (repository)** — *a project folder that git tracks.*
Every change you save with git is recorded, so you can see history and
undo mistakes. A repo can live only on your computer or also on GitHub.

**Commit** — *a saved snapshot of your repo, with a short message
saying what changed.*
"Add favorites view" is a good commit message; "stuff" is not.

**Deploy** — *put your app on the internet at a real URL.*
A **static host** (GitHub Pages, Netlify, Vercel, Cloudflare Pages)
does this for free for simple apps made of HTML, CSS and JavaScript.

**Timebox** — *a fixed amount of time for a task, decided up front.*
When it runs out, you stop and ship what you have. It keeps small
projects small.

---

## Course terms

**Contract** — *a structured agreement on shape and behavior between
two layers.*
Frontend and backend share a contract (the API shape). A function and
its caller share a contract (signature, types, errors). Most production
bugs come from contract drift — one layer assumes a field is `name`,
another writes it as `title`.

**Schema-first** — *define the contract in one canonical place and
generate (or validate against) the rest.*
The opposite is "write the frontend types by hand AND the backend
types by hand AND hope they match." Production codebases use this
pattern at scale (Pydantic + OpenAPI codegen; Zod with shared
type-narrowing).

**Slash command** — *a fast pre-built prompt invoked by typing `/<name>`.*
Lives in `.claude/commands/<name>.md`. Lighter than an agent. Example:
`/route`, `/review-current`. Your kit will eventually have your own.

**Agent (sub-agent)** — *a specialized Claude instance with its own
prompt, tool budget, and stop criteria.*
Lives in `.claude/agents/<name>.md`. Invoked via the `Task` tool.
Example: `submission-reviewer`, `frontend-developer`, `playwright-tester`.
A frozen *role*, the same way a slash command is a frozen *prompt*.

**Pre-commit hook** — *a script that runs before `git commit` and can
block the commit.*
Examples: lint checks, type checks, file-size limits, secret-scanning,
architectural compliance. Production codebases often have a dozen+.
Each one prevents a specific class of mistake.

**Kit artifact** — *a reusable scaffolding piece you authored, living
in `kit/`.*
Pre-commit hooks, slash commands, agents, schemas, regression tests.
The whole curriculum is designed to build this kit incrementally.

**Forcing function** — *a constraint that prevents you from skipping a
hard part.*
"Deployed to a real URL" is a forcing function for actually shipping.
"2-hour timebox" is a forcing function for cutting scope. Pre-commit
hooks are forcing functions for not landing broken code. The
curriculum's briefs are full of them.

**Brief compliance** — *did the deliverable match the stated brief?*
Honored constraints. Met acceptance criteria. Not "did you do a good
job in general" but "did you do *this specific job*."

**LLM-ism** — *a pattern in code that suggests an LLM (Claude/GPT)
wrote it.*
Monolithic files, GPT-style section dividers, British spelling in a
US codebase, gold-plated features the brief didn't ask for,
aspirational READMEs. Not inherently wrong — but worth noticing.

**Regression guard** — *a test that you've proven would catch the
bug.*
Run the test. It passes. Introduce the bug. Re-run. It must fail.
Revert. Re-run. It must pass. THAT cycle is what makes it a guard.
A passing test alone only proves the test exists.

**Progressive disclosure** — *the pedagogical pattern this curriculum
uses.*
Introduce one concept at a time, when there's a concrete need for it.
Don't dump the architecture; let it unfold round-by-round. The
opposite of handing someone a 700-line README on day one.

**Soft cap** — *a milestone that's a floor, not a ceiling.*
Graduation is the soft cap. After graduation, your kit keeps growing.
The curriculum ends; the kit doesn't.

---

Update this file when a new term comes up in a review. Keep entries
one paragraph max.
