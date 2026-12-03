# Project Checkpoint

## Current Stage

The initial documentation and local scaffold are complete.
The baseline was published to GitHub.

The workflow baseline is established: CI check "Python quality",
PR #1, and main protection.
PR #1 is recorded as merged locally as d496bdf.
The development standards were merged as PR #2 in 62e53bc.
The OpenCode assets were merged as PR #3 in e6f65fc.

The project is adding GitHub issue templates and PR standards enforcement.
No configuration-validation implementation, Telegram connection, or OCI
deployment has occurred.

## Repository Baseline

- Repository: frantizek/quiniela-bot.
- Visibility: Public.
- Default intended branch: main.
- Baseline commit before this task: e6f65fc.
- Current task branch: pr-standards.
- Merged workflow PRs: #1, #2, and #3.
- Tracking issue for this task: #4.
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

For PR #3, before commit:
- `uv run --locked pytest -q`: 18 passed, including untracked local
  configuration tests not in that branch.
- Ruff lint and formatting checks passed.
- `git diff --check` passed.
- GitHub check "Python quality" passed.

These are historical results.
They do not establish the results of the current branch's checks.

## Current Task

Add GitHub issue templates and PR standards enforcement.

Files:
- New `.github/workflows/pr-standards.yml`.
- New `.github/ISSUE_TEMPLATE/bug-report.yml`.
- New `.github/ISSUE_TEMPLATE/feature-request.yml`.
- New `.github/ISSUE_TEMPLATE/task.yml`.
- New `.github/ISSUE_TEMPLATE/config.yml`.
- Replaced `.github/pull_request_template.md`.
- Updated `AGENTS.md`, `CONTRIBUTING.md`, `README.md`, `docs/backlog.md`,
  `docs/decisions.md`, `docs/development-workflow.md`, `docs/tooling.md`, and
  `docs/checkpoint.md`.

The task is tooling and documentation only.
No product code, dependency, lockfile, or deployment configuration changes.

The `PR standards` workflow checks the head branch name, the PR title, and the
linked-issue rule for `fix`, `chore`, and `test` PRs.
It adds no third-party action.
Adding the workflow does not make the check required by branch protection.

## Local Results for This Task

Run on `pr-standards` before commit:

- `uv run --locked pytest -q`: 18 passed. This includes the untracked
  configuration tests, which are not part of this branch.
- `uv run --locked ruff check quiniela_bot tests`: all checks passed.
- `uv run --locked ruff format --check quiniela_bot tests`: 6 files already
  formatted.
- `git diff --check`: passed.
- Workflow logic: 19 table-driven cases passed against the extracted shell
  body, covering accepted and rejected branch names, titles, types, and issue
  references.
- Asset validation: the workflow and four issue templates parsed as YAML, and
  the PR template contains every required heading.

The `PR standards` workflow itself has not run on GitHub yet.

## GitHub Verification

- Baseline push: Completed.
- Workflow PR #1: Merged as d496bdf.
- Standards PR #2: Merged as 62e53bc.
- Assets PR #3: Merged as e6f65fc, with an approving review from jfruvalc.
- Main branch protection: Previously applied and verified; not rechecked in
  this task.
- CI recheck for this task: Pending.
- PR standards automation: Added on this branch; not enforced by branch
  protection.

Do not describe this task as merged or its CI as passed.

## Next Bounded Actions

1. Review the diff and the recorded local results.
2. Commit this change after explicit authorization.
3. Push the branch after explicit authorization.
4. Open a PR with a conventional title after explicit authorization.
5. Confirm the `PR standards` check runs and passes on the PR.
6. Obtain the required approval.
7. Merge only after explicit owner authorization and required checks.
8. Decide whether to make `PR standards` a required branch-protection check.
9. Continue the approved configuration validation task.

## Next Product Implementation

After the workflow tasks merge:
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
- Whether `PR standards` becomes a required branch-protection check.

## Unperformed Verification

- Product acceptance tests.
- GitHub CI for this task.
- The `PR standards` workflow run on GitHub.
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
