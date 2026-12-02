---
name: Pull Request
description: Use when preparing, opening, or updating a pull request in this repository. Covers branch naming, base branch, size, verification, title format, linked issues, the PR template, and approval boundaries.
---

# Opening and Updating Pull Requests

Read `AGENTS.md`, `CONTRIBUTING.md`, and `docs/development-workflow.md` first.

## 1. Branch and Base

- Branch from an up-to-date `main`.
- Target `main` unless the owner approves another base.
- Use at most three hyphen-separated words with no type prefix:
  `registration-capacity`, not `feat/registration-capacity`.
- Do not rename historical branches.

## 2. Scope and Size

Inspect before opening:

```text
git diff --stat origin/main...HEAD
```

- Keep one logical change per PR.
- Separate product code, repository governance, and tooling changes.
- If the diff mixes independent concerns or is too large to review carefully,
  stop and propose a split.

## 3. Pre-Push Verification

Run from the repository root and record the actual results:

```text
uv run --locked pytest -q
uv run --locked ruff check quiniela_bot tests
uv run --locked ruff format --check quiniela_bot tests
git diff --check
```

- Never claim a check passed unless it was run.
- Local success does not prove GitHub CI passed.
- New or changed behavior needs a test.

## 4. Title

Use `type(scope): summary`.

- Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`.
- The scope is optional and must be a single lowercase area name.
- No comma-separated scopes.
- The summary describes the user-visible reason or effect.

Examples:

- `docs: adopt project development standards`
- `fix(config): reject a blank database path`
- `test(registration): cover concurrent final-slot claims`

## 5. Linked Issue

- `fix`, `chore`, and `test` PRs reference an existing issue with
  `Closes #<number>` or `Fixes #<number>`.
- `feat`, `docs`, and `refactor` PRs are exempt.
- If the required issue does not exist, search open issues or ask before
  opening the PR.

## 6. Description

Keep every heading from `.github/pull_request_template.md`.

- State the problem, the change, and why the change works.
- Record the commands that were actually run.
- Note remaining limitations or risks.
- Add a screenshot or short recording for user-visible Telegram changes.
- Keep the description brief and in your own words. Do not paste a long
  AI-generated write-up.

## 7. Approval Boundaries

Each of these needs explicit owner approval and is never implied by approval to
edit code or to open a PR:

- Creating or switching branches.
- Committing.
- Pushing.
- Opening or editing a pull request.
- Merging.
- Changing repository settings.
- Deploying.

Merging does not authorize deployment.
