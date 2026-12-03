# Contributing to Quiniela-Bot

Quiniela-Bot is a Python Telegram bot for recreational quinielas.
Read `AGENTS.md` first. It remains authoritative for scope, authorization,
security, and approval rules.

## Accepted Changes

The changes most likely to be accepted are:

- Bug fixes.
- Tests for existing behavior.
- Documentation improvements.
- Small, focused code improvements.
- Environment or tooling fixes that do not expand product scope.

Product behavior changes require an approved requirement or decision.
Do not add score calculation, football rules, fixtures, sports APIs, payments,
withdrawals, substitutions, channels, a web dashboard, or runtime AI.

When in doubt, open an issue and wait for approval before implementing.

## Before You Start

1. Read `docs/requirements.md` and `docs/decisions.md`.
2. Select one bounded backlog task from `docs/backlog.md`.
3. Define the scope and acceptance checks.
4. Create or link the issue required for `fix`, `chore`, and `test` work.
5. Create a short-lived branch.
6. Confirm the current branch before editing.

Do not implement directly on `main`.
Do not mix unrelated changes in one branch or PR.

## Development Setup

Requirements:

- Python 3.12.
- uv.
- A project-local `.venv`.

From the repository root:

```text
uv sync --locked --python 3.12
```

Do not maintain `requirements.txt` independently.
Do not change dependencies or `uv.lock` outside an approved task.
Do not use real Telegram tokens, live databases, backups, or participant
records for development or tests.

## Verification

Run from the repository root before committing:

```text
uv run --locked pytest -q
uv run --locked ruff check quiniela_bot tests
uv run --locked ruff format --check quiniela_bot tests
git diff --check
```

Tests must cover changed behavior.
Never claim a check passed unless it was executed.
Passing local checks does not prove GitHub CI passed.

For collection diagnostics:

```text
uv run --locked pytest --collect-only -q
```

## Branch Names

Use at most three hyphen-separated words.
Do not use slashes or type prefixes such as `feat/` or `fix/`.

Examples:

- `opencode-standards`
- `config-validation`
- `registration-capacity`

Existing historical branches keep their names.

## Commit Messages and PR Titles

Use `type(scope): summary`.

Allowed types are `feat`, `fix`, `docs`, `chore`, `refactor`, and `test`.
The scope is optional and must be a single lowercase area name.
Do not use comma-separated or multi-area scopes.

Examples:

- `docs: adopt project development standards`
- `fix(config): reject a blank database path`
- `test(registration): cover concurrent final-slot claims`

Explain why the change matters from a user or maintainer perspective.
Do not use generic messages such as "improve experience".
If there are conflicts, report them instead of resolving them silently.

## Pull Requests

Keep each PR focused on one logical change.
Split large or independent changes before opening a PR.

For `fix`, `chore`, and `test` PRs, reference an existing issue in the PR body:

```text
Closes #<number>
```

`feat`, `docs`, and `refactor` PRs are exempt from the linked-issue rule.
The `PR standards` check fails when a `fix`, `chore`, or `test` PR has no linked
issue.

Use the repository PR template and keep every required heading.
At minimum, record:

- The problem and the change.
- Why the change works.
- The exact commands and checks that were run.
- Any remaining limitation or risk.

Keep the description brief and written in your own words.
Long AI-generated descriptions may be ignored.
AI-assisted review is not independent human approval.

For user-visible Telegram changes, include a screenshot or short recording when
practical.

## Issues

Open an issue from `.github/ISSUE_TEMPLATE/`:

- `bug-report.yml` for behavior that should be fixed.
- `feature-request.yml` for a change that fits the project scope.
- `task.yml` for a bounded development, tooling, or documentation task.

Blank issues are disabled.
`fix`, `chore`, and `test` PRs need an existing issue, so open it first.

Do not include secrets, real tokens, live databases, backups, participant
records, or production logs in an issue.
Redact identifiers and payloads before sharing logs.

A useful bug report includes:

- What happened and what you expected.
- The commit or version.
- Python version.
- Telegram client and operating system.
- Minimal reproduction steps.
- A redacted error excerpt or screenshot.

A useful feature request explains the problem, the proposed behavior, and why
it belongs in this project's scope.

## Review and Merge

- Inspect the diff and the actual check results.
- Resolve blocking findings before merging.
- Record the approving reviewer.
- Merge only after the owner explicitly authorizes it.
- Prefer squash merging for bounded tasks.
- Do not enable automatic merging.
- Merging does not deploy the application.

See `docs/development-workflow.md` for the full workflow and approval rules.
