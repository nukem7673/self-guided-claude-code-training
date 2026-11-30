# /next-challenge

Advance to the next challenge in `CHALLENGES.md` after the previous one
has been reviewed and passes its acceptance criteria.

## What this does

1. Reads `CHALLENGES.md` to find the next unstarted challenge.
2. Verifies the previous round's `review.md` ends with `**Advance:**`
   (not `**Iterate:**` or `**Pause...**`).
3. Creates `rounds/<NN+1>-<slug>/submission/` as the working directory
   for the new round.
4. Prints the next challenge's brief, constraints, and acceptance
   criteria so you can start.

## When to run

After `/review-current` ends with `**Advance:**`. Not before.

If your last review said `**Iterate:**`, run that work first.

## How to invoke

```
claude
```

Then:

```
/next-challenge
```

## Instructions to the LLM

When `/next-challenge` is invoked:

1. Read `CHALLENGES.md` and find the lowest-numbered challenge whose
   row in the "Quick map" table says `locked` (or `ready`, for
   challenge 01 on a fresh checkout).
2. Determine the "most recent round" by listing `rounds/` and picking
   the highest-numbered directory whose name does NOT start with `00-`
   and does NOT contain `example`. The `00-example-*` directory is a
   worked example — never treat it as the trainee's progress.
3. Read that round's `review.md`. If it ends with `**Advance:**`,
   proceed. If `**Iterate:**` or `**Pause...**`, refuse and explain
   why. (Special case: if no non-example round exists yet, the
   trainee is starting fresh — proceed to step 4 with challenge 01.)
4. Create `rounds/<NN>-<slug>/submission/` (empty directory). Use the
   slug from the challenge title — lowercase, hyphen-separated.
5. Update the `Status` column in `CHALLENGES.md` for the prior round
   to `✅` and the new round to `started`.
6. Print the next challenge's brief verbatim so the trainee can start.

If no `locked`/`ready` rows remain: tell the trainee the curriculum
is complete and point them at `GRADUATION.md` to verify their kit
before declaring graduation.
