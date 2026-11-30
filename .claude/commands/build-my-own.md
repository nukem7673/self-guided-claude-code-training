# /build-my-own

Guides you through authoring a specific kit artifact (pre-commit hook,
slash command, agent definition, schema, or regression test). Produces
a skeleton + TODO markers + walks you through the design decisions —
**you write the actual substance.**

## Why this exists

The curriculum's whole point is that you graduate with a kit you
wrote yourself. This command produces the skeleton; you fill it in.
Future-you will be able to author the next one unassisted because of
the muscle this builds.

## How to invoke

```
claude
```

Then:

```
/build-my-own <artifact-type>
```

Supported `<artifact-type>` values:

- `pre-commit-hook` (challenge 04)
- `slash-command` (challenge 05)
- `agent-definition` (challenge 06)
- `typed-schema` (challenge 07)
- `regression-test` (challenge 08)

## What you'll get

1. A skeleton file at the correct `kit/` path with TODO markers for
   each piece of substance you need to author.
2. A short explanation of WHY each section of the artifact exists.
3. 3–5 concrete questions to answer as you fill in the skeleton.
4. The agent will NOT write the substance for you. That's the point.

## Instructions to the LLM

When `/build-my-own <artifact-type>` is invoked:

1. Use the `Task` tool to invoke the `scaffolding-builder` agent.
2. Pass the artifact type as input.
3. Wait for the agent to produce the skeleton + the questions.
4. Present both to the user. Do not fill in the substance yourself.

If the user asks you to "just write it for me," refuse politely and
explain the pedagogical reason. They learn by writing.
