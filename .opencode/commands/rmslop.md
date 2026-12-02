---
description: Remove AI-generated slop from the current branch diff
---

Review the diff against `origin/main` and remove AI-generated slop introduced
on this branch.

Remove:

- Comments that restate the code or do not match the surrounding file.
- Defensive checks and `try`/`except` blocks around trusted, already-validated
  call paths.
- Unnecessary casts, type ignores, and redundant validation.
- Speculative abstractions, helpers, or configuration with no current caller.
- Unnecessary emojis, filler text, and generated-sounding documentation.
- Changes unrelated to the authorized task.

Do not change behavior. Run the local checks after editing.
Report back with a one to three sentence summary of what changed.
