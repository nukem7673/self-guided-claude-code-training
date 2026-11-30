# `kit/pre-commit-hooks/` — your guardrails

Each `.sh` (or `.py`) file here is a pre-commit hook you authored —
an architectural safety net for your future projects.

Challenge 04 produces your first one: `check-file-size.sh`.

## Required structure

Every hook script must have:

1. **Shebang** (`#!/usr/bin/env bash` or `#!/usr/bin/env python3`)
2. **Header comment** with: what it prevents, why it matters, when
   to use it
3. **Strict error handling** (`set -euo pipefail` for bash)
4. **Clear exit codes** (0 = pass, non-zero = block commit)
5. **Helpful error messages** when blocking (tell the user how to fix)

See `/build-my-own pre-commit-hook` for a skeleton template.

## Registering a hook

In a project's `.pre-commit-config.yaml`:

```yaml
- repo: local
  hooks:
    - id: check-file-size
      name: Check file size
      entry: kit/pre-commit-hooks/check-file-size.sh
      language: script
      pass_filenames: false
```

## Common hook ideas

(For inspiration — not a copy-list. Author your own.)

- File size cap
- Block console.log in production code
- Reject commits with TODO/FIXME markers in main branch files
- Enforce that every new test file has at least one assertion
- Block .env or credentials files from being committed
- Verify schema files match their generated types
