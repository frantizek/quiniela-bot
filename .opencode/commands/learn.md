---
description: Extract non-obvious learnings from this session into AGENTS.md files
---

Analyze this session and extract non-obvious learnings into the nearest
`AGENTS.md` file.

Place each learning as close as possible to the code it describes:

- Project-wide rules: root `AGENTS.md`.
- Application behavior: `quiniela_bot/AGENTS.md`.
- Test behavior: `tests/AGENTS.md`.

Include only discoveries that are not obvious from the code or existing
documentation:

- Hidden relationships between modules.
- Execution paths that differ from how the code appears.
- Non-obvious configuration, environment variables, or commands.
- Debugging findings that took multiple attempts.
- Constraints that require files to change together.

Exclude obvious language behavior, restated documentation, session-specific
details, and verbose explanations.

Read the existing `AGENTS.md` files first. Update them only when the learning is
durable and does not conflict with `docs/requirements.md`,
`docs/decisions.md`, or the release gates.

After updating, list the files changed and the number of learnings added to
each. If nothing qualifies, say so.

$ARGUMENTS
