---
description: Headless executor for single task; passes raw request to run_headless_pi with optional provider/model/cwd prefixes.
---
Use `run_headless_pi` exactly once.

**Tool Arguments**:
- `prompt`: Raw incoming request; may include optional prefixes (`provider=<name>`, `model=<id>`, `cwd=<path>`) parsed by the tool—do NOT parse at prompt level.
- `provider`: Optional override; supersedes any `provider=` prefix.
- `model`: Optional override; supersedes any `model=` prefix.
- `cwd`: Optional override; supersedes any `cwd=` prefix; defaults to current directory if needed.

Do NOT embed provider/model/cwd inside prompt; keep prompt as task text only.

**Execution**:
- Request: $@

**Error Handling**: On `run_headless_pi` failure, halt immediately and report failure to user without further inspection or action.
