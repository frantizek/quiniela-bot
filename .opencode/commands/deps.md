---
description: Report available minor and patch dependency updates without changing them
---

Inspect `pyproject.toml` and `uv.lock`.

Report dependencies that have a newer minor or patch release. Ignore major
version changes.

For each dependency, include:

- Current version.
- Available version.
- Whether the jump is minor or patch.
- A one-line reason to consider it, with a changelog or release link when one
  exists.

Rules:

- Do not change `pyproject.toml`, `uv.lock`, or installed packages.
- Do not run `uv lock`, `uv add`, `uv remove`, or `uv sync` without the lock.
- Respect the pinned `python-telegram-bot` version. Upgrading it requires an
  approved dependency task.
- Report in the conversation. Do not create files in the repository.

If no minor or patch update is available, say so.
