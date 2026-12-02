# Development Workflow

Status: Verified workflow baseline; OpenCode standards adoption in progress.

Workflow commit e2484b6 was pushed on the historical branch
chore/development-workflow.
GitHub CI check "Python quality" completed successfully for e2484b6.
Main protection was applied and verified.

PR #1 is recorded as merged in local history as d496bdf.
This document does not re-verify GitHub settings or CI for that merge.

## 1. Purpose

Deliver small, tested changes through branches and pull requests.

The initial baseline was published directly as a one-time bootstrap.
Subsequent project changes use this workflow.

Merging does not deploy to OCI.

## 2. Branch Strategy

- main contains reviewed project changes.
- Use one short-lived branch per bounded task.
- Do not implement directly on main.
- Avoid unrelated changes in a single PR.

New branch names use at most three hyphen-separated words.
Do not use slashes or type prefixes such as `feat/` or `fix/`.

Examples:
- opencode-standards
- config-validation
- database-schema
- registration-capacity

Existing branches keep their historical names.

Before creating a new task branch:
- Finish or preserve current work.
- Update local main from origin/main.
- Create the branch from the updated baseline.

Do not discard another task's uncommitted changes.

## 3. Task Lifecycle

1. Select a bounded backlog task.
2. Define scope and acceptance tests.
3. Create or link the issue required for fix, chore, or test work.
4. Create the task branch using the branch naming rule.
5. Plan the implementation.
6. Implement and verify locally.
7. Review the diff.
8. Commit and push the branch after explicit authorization.
9. Open a PR with a conventional title targeting main.
10. Inspect GitHub CI and review findings.
11. Obtain required approvals.
12. Merge only after explicit owner authorization.
13. Update local main and begin the next task.

## 4. Local Quality Gate

Run from the repository root:

- uv run --locked ruff check quiniela_bot tests
- uv run --locked ruff format --check quiniela_bot tests
- uv run --locked pytest -q
- git diff --check

Run all four before committing and record the actual results.
Tests must cover changed behavior.
Passing environment smoke tests alone does not verify product features.

## 5. CI Baseline

Workflow file: .github/workflows/ci.yml

Initial design:
- PRs targeting main.
- Pushes to main.
- Manual dispatch.
- One Linux job using Python 3.12.
- uv 0.7.9.
- Locked dependency synchronization.
- Ruff lint, formatting, and pytest.
- No secrets or deployment credentials.
- No automatic deployment.

Initial and verified check name: Python quality.

The GitHub CI check "Python quality" completed successfully for workflow
commit e2484b6. It is now a required main-protection check.
Future workflow changes require a fresh CI result.

Action revisions and tooling upgrades require review.

## 6. Review Policy

The author inspects the diff and actual test results.
The author verifies the branch name, PR title, linked issue when required,
and template.

An independent reviewer is a different eligible GitHub user.
The PR author cannot satisfy an independent approving-review requirement.

AI review is assistance, not a required human approval.

Current status: cibervicho and jfruvalc were invited.
Invitation acceptance and independent approval are not yet confirmed.

Until independent approval is granted:
- Record author review and AI-assisted findings.
- Do not claim independent approval.
- Do not bypass the configured approval requirement.

Once approval is granted:
- Record the approving reviewer.
- Resolve blocking findings before merging.

## 7. Verified Main Protection

Applied and verified on main:
- Required check: Python quality.
- Strict/up-to-date branch requirement enabled.
- One approving review required.
- Stale approvals dismissed.
- Conversation resolution required.
- Protection enforced for administrators.
- Force pushes and main deletion disabled.

Workflow files alone do not enforce branch protection.
Do not bypass or routinely override these protections.
Independent approval is configured as required, but approval for PR #1 is
not confirmed.

## 8. Merge Policy

Prefer squash merging for bounded task PRs.
Do not enable automatic merging as part of this setup.

The owner explicitly authorizes merging after:
- Relevant local checks pass.
- Required CI passes.
- Blocking findings are resolved.
- Required human approvals are satisfied.
- The PR title, linked issue, and template are correct.

Never merge solely because an AI says the change is ready.

## 9. Commit and PR Standards

Commit messages and PR titles use `type(scope): summary`.

Allowed types are `feat`, `fix`, `docs`, `chore`, `refactor`, and `test`.
The scope is optional and must be a single lowercase area name.
Do not use comma-separated or multi-area scopes.

Keep one logical change per PR.
Split large or independent changes before opening a PR.

`fix`, `chore`, and `test` PRs reference an existing issue with
`Closes #<number>` or `Fixes #<number>`.
`feat`, `docs`, and `refactor` PRs are exempt.

Use the repository PR template and keep every required heading.
Keep descriptions brief. Explain the problem, the change, and the actual
verification.
Do not paste long AI-generated descriptions.

PR template replacement and automated PR standards are implemented in a
separate bounded task.
Until that task merges, the existing template and CI remain in effect, and
the linked-issue rule applies to new PRs as a human convention.

## 10. OpenCode Permissions

OpenCode may analyze or edit only the authorized task scope.

Separate explicit approval is required for:
- Creating or switching branches.
- Committing.
- Pushing.
- Creating PRs.
- Merging.
- Modifying repository settings.
- Deployment and infrastructure changes.

Do not read secrets or production records.
Do not perform unauthorized Git operations.

The project adopts a permission configuration in
`.opencode/opencode.jsonc`.
It does not replace these rules.
Shared-state Git operations and repository commands use `ask` so the owner can
approve a specific operation; a `deny` rule could not be overridden by an
approval prompt.

## 11. Deployment Boundary

CI verifies repository changes only.
It must not contain OCI credentials or deployment steps.

Deployment remains a separately approved operational task.

## 12. Current Setup Status

Historical setup:
- Public GitHub repository created.
- Initial baseline published.
- Workflow files prepared on the historical chore/development-workflow
  branch.

Verified current status:
- Workflow commit e2484b6 was pushed.
- GitHub CI check "Python quality" completed successfully for e2484b6.
- Main protection was applied and verified; see section 7.
- PR #1 is recorded as merged in local history as d496bdf.
- PR #2 is recorded as merged in local history as 62e53bc.
- cibervicho and jfruvalc were invited; acceptance is unconfirmed.
- Approval history for the merged PRs is not re-verified in this task.

Current task:
- Add OpenCode agents, commands, configuration, skills, and glossary on
  `opencode-assets`.
- This task does not implement product behavior or deployment.

Pending:
- Commit, push, CI recheck, and review for the asset update.
- Issue templates and PR standards enforcement.
- No configuration implementation or OCI deployment has occurred.

## Document Boundary

This document defines workflow rules and records verified setup.
Future repository enforcement and CI results must be verified separately.