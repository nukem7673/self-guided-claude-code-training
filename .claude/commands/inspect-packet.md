# /inspect-packet

Forensic inspection of a code packet (directory or zip). Surfaces
LLM-isms, hygiene gaps, and brief-compliance signals — without rendering
a verdict.

Useful as:
- A pre-submission sanity check ("what's wrong before I run /review-current?")
- A standalone audit of any code dropped on you
- A sub-step inside `/review-current`

## How to invoke

```
claude
```

Then, with a path argument:

```
/inspect-packet rounds/04/submission/
```

Or:

```
/inspect-packet ~/Downloads/their-app.zip
```

## What you'll get

A structured report covering:

1. **Brief compliance** (if the packet is inside a `rounds/NN/`)
2. **Hygiene** (README, .gitignore, secrets, clutter)
3. **LLM-isms** (monolithic files, GPT-style decorators, British spelling
   in a US codebase, gold-plating, aspirational README)
4. **Code quality** (file-size distribution, TODOs, dead code, deprecated patterns)

No verdict. No "next tasks." Pure findings. Use it to decide what to
fix yourself before formal review.

## Instructions to the LLM

When `/inspect-packet <path>` is invoked:

1. Use the `Task` tool to invoke the `packet-inspector` agent.
2. Pass the path as the agent's input.
3. Wait for the agent to finish. Print its report verbatim.
4. Do not add commentary, recommendations, or verdicts — the agent's
   contract is "findings only."

If no path is given, ask the user which packet to inspect (recommend
the latest round's `submission/` if one exists).
