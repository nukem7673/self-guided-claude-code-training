# `kit/schemas/` — your typed contracts

Each `.ts` or `.py` file here is a canonical schema you authored —
the single source of truth for one shape of data.

Challenge 07 produces your first one: `settings.ts` (or `.py`).

## Required structure

Every schema file must have:

1. **One canonical schema definition** (Zod for TS, Pydantic for Python)
2. **A `parseSafe` (or `parse_safe`) function** with documented fallback
   behavior when the input is invalid
3. **Header comment** explaining: what this represents, where it's used,
   the fallback strategy
4. **No duplicate definitions** — the schema lives HERE; consumers
   import from here

See `/build-my-own typed-schema` for a skeleton template.

## The contract rule

Once a schema lives here, **all reads and writes of this shape MUST go
through it.** No direct `JSON.parse` on raw localStorage. No
hand-rolled validators elsewhere. One source of truth.

## When you'd add a new schema

Anything that crosses a layer boundary:

- Persisted state (localStorage, IndexedDB, DB row)
- API request/response shapes
- Configuration files
- IPC / postMessage payloads
- Anything sent to or received from a third party

If two layers ever disagreed about a shape, that's a missing schema.
