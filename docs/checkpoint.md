# Project Checkpoint

## Current Stage

The initial documentation and local scaffold are complete.
The baseline was published to GitHub.

The workflow baseline is established: CI check "Python quality",
PR #1, and main protection.
PR #1 is recorded as merged locally as d496bdf.
The development standards were merged as PR #2 in 62e53bc.

The project is adding OpenCode agents, commands, configuration, skills, and the
Mexican Spanish glossary.
No configuration-validation implementation, Telegram connection, or OCI
deployment has occurred.

## Repository Baseline

- Repository: frantizek/quiniela-bot.
- Visibility: Public.
- Default intended branch: main.
- Baseline commit before this task: 62e53bc.
- Current task branch: opencode-assets.
- Merged workflow PRs: #1 and #2.
- GitHub re-verification of branch protection: not performed in this task.

The current branch and working state must be verified locally before
subsequent operations.

## Previously Verified Local Results

For the initial scaffold:
- Python 3.12.10.
- python-telegram-bot 22.8.
- pytest 8.4.2.
- Ruff 0.17.6.
- Three environment tests passed.
- Source lint and formatting passed.
- .venv is ignored by Git.

These are environment checks, not product acceptance tests.
They do not establish the results of the current branch's checks.

## Current Task

Add the OpenCode V2 project assets.

Files:
- New `.opencode/opencode.jsonc`.
- New `.opencode/agents/reviewer.md`.
- New `.opencode/agents/translator.md`.
- New `.opencode/commands/` with `commit`, `check`, `deps`, `issues`, `learn`,
  `rmslop`, `spellcheck`, and `translate`.
- New `.opencode/skills/` with `pull-request`, `unit-tests`,
  `integration-tests`, `telegram-copy`, `release-gate`, and
  `opencode-config`.
- New `.opencode/glossary/es-MX.md`.
- Updated `AGENTS.md`, `README.md`, `docs/backlog.md`,
  `docs/development-workflow.md`, `docs/tooling.md`, and
  `docs/checkpoint.md`.

The task is tooling and documentation only.
No product code, dependency, lockfile, CI workflow, or deployment
configuration changes.

The configuration pins no model.
Permissions deny secrets, live data, backups, and logs, and require approval for
external directories and shared-state Git operations.

## Local Results for This Task

Run on `opencode-assets` before commit:

- `uv run --locked pytest -q`: 18 passed. This includes the untracked
  configuration tests, which are not part of this branch.
- `uv run --locked ruff check quiniela_bot tests`: all checks passed.
- `uv run --locked ruff format --check quiniela_bot tests`: 6 files already
  formatted.
- `git diff --check`: passed.
- Asset validation: the JSONC parsed with 53 permission rules, and all 16
  agent, command, and skill files had valid frontmatter.

Agents and skills were discovered live after saving.
Commands were not separately exercised.

## GitHub Verification

- Baseline push: Completed.
- Workflow PR #1: Merged as d496bdf.
- Standards PR #2: Merged as 62e53bc.
- Main branch protection: Previously applied and verified; not rechecked in
  this task.
- Invited reviewers: cibervicho and jfruvalc.
- Invitation acceptance and independent approval: Not confirmed.
- CI recheck for this task: Pending.
- PR standards automation: Not implemented.

Do not describe this task as merged or its CI as passed.

## Next Bounded Actions

1. Review the diff and the recorded local results.
2. Commit this change after explicit authorization.
3. Push the branch after explicit authorization.
4. Recheck GitHub CI after the push.
5. Open a PR with a conventional title after explicit authorization.
6. Obtain the required approval.
7. Merge only after explicit owner authorization and required checks.
8. Add issue templates and PR standards enforcement.
9. Continue the approved configuration validation task.

## Next Product Implementation

After the standards and asset tasks merge:
- Continue the approved configuration validation task.
- Implement the approved configuration contract.
- Test without real secrets or Telegram connections.
- Proceed to the next bounded backlog task only after review and merge.

## Remaining Decisions

- Final Telegram commands and button layout.
- OCI capacity validation and systemd service configuration.
- Retention and deletion.
- Real-participant acceptance of the correction limitation.
- Deadline and weekly availability.
- Mexican Spanish tone for bot copy (O-008).
- Whether PR standards automation becomes a required branch-protection check.

## Unperformed Verification

- Product acceptance tests.
- GitHub CI for this task.
- OpenCode command discovery. Agents and skills were discovered live, but
  commands were not separately exercised.
- Deployment checks.
- Backup restore.
- Private-group rehearsal.

## Session Handoff

Update actual task progress and checks.
Keep historical results distinct from current verification.
Do not include secrets, live records, or full logs.
Do not invent commit identifiers or approvals.

## Document Boundary

This checkpoint summarizes progress.
Requirements, decisions, and workflow rules remain authoritative.
