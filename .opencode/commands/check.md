---
description: Run the project's local checks and report the actual results
---

Run these commands from the repository root, one at a time:

```text
uv run --locked pytest -q
uv run --locked ruff check quiniela_bot tests
uv run --locked ruff format --check quiniela_bot tests
git diff --check
```

Report the exact result of each command. Do not claim a check passed unless it
was executed in this session.

If pytest fails to collect tests, run:

```text
uv run --locked pytest --collect-only -q
```

Do not change code, dependencies, or configuration unless the user asks.
Do not commit, push, or open a pull request.
