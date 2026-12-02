---
description: Inspect the current changes and propose a conventional commit message
---

Prepare a commit for the current branch.

1. Read `AGENTS.md` and `CONTRIBUTING.md`.
2. Inspect `git status --short`, `git diff`, and `git diff --cached`.
3. Identify the files that belong to the authorized task.
4. Point out unrelated or untracked files that should stay out of this commit.
5. Propose one `type(scope): summary` message using `feat`, `fix`, `docs`,
   `chore`, `refactor`, or `test`.
6. Explain in one or two sentences why the change matters to a user or
   maintainer. Do not use generic summaries.

Rules:

- Do not stage, commit, push, or open a pull request without explicit approval.
- Do not fix merge conflicts. Stop and report them.
- Do not include secrets, live data, dependency changes, or lockfile changes
  that are outside the authorized task.

Show the exact files to stage and the exact commit command you recommend.
