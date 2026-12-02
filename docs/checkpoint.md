# Project Checkpoint

## Current Stage

The initial documentation and local scaffold are complete.
The baseline was published to GitHub.

The workflow baseline is established: CI check "Python quality",
PR #1, and main protection.
PR #1 is recorded as merged in local history as d496bdf.

The project is adopting OpenCode development standards in documentation.
No configuration-validation implementation, Telegram connection, or OCI
deployment has occurred.

## Repository Baseline

- Repository: frantizek/quiniela-bot.
- Visibility: Public.
- Default intended branch: main.
- Baseline commit before this task: d496bdf.
- Current task branch: opencode-standards.
- Workflow PR: #1, recorded as merged locally.
- GitHub re-verification of PR #1 and branch protection: not performed in
  this task.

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

Adopt the transferable OpenCode development standards in documentation.

Files:
- Updated AGENTS.md.
- New CONTRIBUTING.md.
- Updated docs/decisions.md.
- Updated docs/backlog.md.
- Updated docs/development-workflow.md.
- Updated docs/tooling.md.
- Updated docs/checkpoint.md.
- Updated README.md.
- New quiniela_bot/AGENTS.md.
- New tests/AGENTS.md.

The task is documentation-only.
No product code, dependency, lockfile, CI workflow, or deployment
configuration changes.

The adopted standards cover branch names, commit and PR titles, focused PRs,
linked issues, Python style, testing, and OpenCode project assets.
OpenCode assets and PR enforcement are separate bounded follow-up tasks.

## GitHub Verification

- Baseline push: Completed.
- Workflow PR #1: Recorded as merged locally as d496bdf.
- Main branch protection: Previously applied and verified; not rechecked in
  this task.
- Invited reviewers: cibervicho and jfruvalc.
- Invitation acceptance and independent approval: Not confirmed.
- CI recheck for this task: Pending.
- PR standards automation: Not implemented.

Do not describe this task as merged or its CI as passed.

## Next Bounded Actions

1. Run local checks for this documentation update.
2. Review and commit this update after explicit authorization.
3. Push the update after explicit authorization.
4. Recheck GitHub CI after the push.
5. Open a PR with a conventional title after explicit authorization.
6. Obtain the required approval.
7. Merge only after explicit owner authorization and required checks.
8. Start the OpenCode assets task: agents, commands, and configuration.
9. Then add skills, glossary, issue templates, and PR standards enforcement.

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
- CI recheck for this documentation update.
- OpenCode asset discovery, after those assets exist.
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
