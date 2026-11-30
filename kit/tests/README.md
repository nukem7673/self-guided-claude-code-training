# `kit/tests/` — your regression guards

Each `.spec.ts` file here is a test you authored — evidence that a
specific class of bug cannot quietly come back.

Challenge 08 produces your first one.

## What makes a test belong here

A test belongs here if you can answer YES to all three:

1. **Does it assert observable behavior?** (Sound played, element appeared,
   URL changed — not "function X was called.")
2. **Have you proven it catches the bug?** Introduce the bug → run the
   test → confirm fail. Revert → confirm pass.
3. **Would a future you (or teammate) understand what it guards against
   from the test name + assertion alone?**

If any answer is NO, it's not a regression guard. It's just code.

## Required structure

```typescript
import { test, expect } from '@playwright/test';

/**
 * Which bug-shape this test guards against. (One sentence.)
 *
 * Proven on YYYY-MM-DD:
 *   1. Clean run: passes.
 *   2. Introduced bug: <what>. Test failed at <line>.
 *   3. Reverted: passes again.
 */
test('observable behavior under test', async ({ page }) => {
  // ...
});
```

See `/build-my-own regression-test` for a skeleton template.

## Storing proof

Each test should have a sibling `proof/` directory with screenshots
of the passing + failing states from when you authored it. This is
evidence you actually ran the prove-it cycle.
