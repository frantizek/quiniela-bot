# Agent Instructions

## Authority

Quiniela-Bot is a Python Telegram bot for recreational quinielas.

- docs/requirements.md defines product behavior.
- docs/decisions.md records accepted decisions.
- docs/tooling.md defines approved tooling.
- docs/development-workflow.md defines branch, PR, and approval rules.
- docs/checkpoint.md summarizes progress.

Report conflicts instead of silently choosing a new rule.

## Language

Use English for documentation, identifiers, and developer comments.
Use Mexican Spanish for actual Telegram messages and buttons.
Describe interface behavior in English in documentation.

## Product Scope

- Owner/admin determines advancement and elimination.
- No score calculation, football rules, fixtures, sports APIs,
  payments, or runtime AI.
- One non-terminal quiniela per group.
- Support 2 to 32 teams, including non-powers of two.
- Participant capacity equals team count.
- One registration per Telegram user ID per quiniela.
- No withdrawals or substitutions.
- Draw automatically when full.
- Persist assignments; never redraw or edit them.
- Elimination does not remove participants from Telegram.
- Cancellation is allowed only in DRAFT, OPEN, or ACTIVE.
- Preserve canceled quiniela history.
- No result editing or undo without an approved scope change.

## Authorization and Confirmation

- Current group owner and all current administrators are authorized.
- No separate authorized-user list.
- Require identifiable administrative actors.
- Verify current authorization for every privileged action.
- Recheck authorization at confirmation.
- Fail closed when verification is unavailable.
- Only the initiating administrator may confirm.
- Expire confirmations after 10 minutes.
- Reject consumed, expired, or stale confirmations.
- Follow D-011 for business-state version behavior.

## Tooling

- Python 3.12.
- uv, pyproject.toml, uv.lock, and project-local .venv.
- python-telegram-bot initially pinned to 22.8.
- pytest and Ruff.
- Standard-library sqlite3 for persistence.
- One application process.
- Separate OCI systemd service with long polling.

Do not independently maintain requirements.txt.
Do not change dependencies or the lockfile outside an approved task.

OCI configuration and capacity validation remain unresolved.
Do not infer deployment readiness from local or CI success.

## Working Rules

- Read only files relevant to the current task.
- Avoid repository-wide scans and agent fan-out.
- Complete one bounded task at a time.
- Split large tasks before implementation.
- State assumptions and blockers.
- Prefer simple code over speculative abstractions.
- Do not implement code during documentation-only tasks.
- Do not implement directly on main.
- Confirm the current branch before making authorized edits.
- Do not modify the existing bot or its runtime resources.

Explicit approval is required for:
- Creating or switching branches.
- Committing.
- Pushing.
- Creating pull requests.
- Merging.
- Changing GitHub repository settings.
- Deployment or infrastructure changes.

Approval for code edits does not authorize these operations.
Approval for one Git operation does not authorize later operations.

## Branch Names

Use at most three hyphen-separated words.
Do not use slashes or type prefixes such as `feat/` or `fix/`.

Examples:
- `opencode-standards`
- `config-validation`
- `registration-capacity`

Existing historical branches keep their names.
Apply this rule to branches created after D-016.

## Commits and PR Titles

Use conventional messages: `type(scope): summary`.

Allowed types:
- `feat`
- `fix`
- `docs`
- `chore`
- `refactor`
- `test`

The scope is optional and must be a single lowercase area name.
Do not use comma-separated or multi-area scopes.
Summaries are specific and describe the user-visible reason or effect.

Examples:
- `docs: adopt project development standards`
- `fix(config): reject a blank database path`
- `test(registration): cover concurrent final-slot claims`

## Pull Requests

- Keep one logical change per PR.
- Split large or independent changes before opening a PR.
- For `fix`, `chore`, and `test` PRs, reference an existing issue with
  `Closes #<number>` or `Fixes #<number>`.
- `feat`, `docs`, and `refactor` PRs are exempt from the linked-issue rule.
- The `PR standards` CI check enforces branch names, PR titles, and the
  linked-issue rule for new pull requests.
- Use the repository PR template and keep every required heading.
- Keep descriptions brief. Explain the problem, the change, and the actual
  verification.
- Do not paste long AI-generated descriptions.
- Include a screenshot or short recording for user-visible Telegram changes.
- Do not push, open, or merge a PR without explicit owner authorization.

## Style Guide

- Prefer simple code over speculative abstractions.
- Keep logic in one function until reuse or a genuinely complex boundary
  justifies a helper.
- Validate unknown values at the boundary that owns them and pass typed
  values inward.
- Do not revalidate values already guaranteed by a schema, constructor, or
  internal type.
- Avoid `try`/`except` blocks that hide failures or guard trusted code.
- Prefer early returns over nested conditionals.
- Add comments for non-obvious constraints and surprising behavior, not for
  obvious assignments.
- Keep documentation, identifiers, and developer comments in English.
- Keep user-facing Telegram text and buttons in Mexican Spanish.
- Do not add unnecessary emojis, defensive checks, casts, or generated filler.
- Keep secrets and participant data out of code, tests, logs, and examples.

## Testing

- Use synthetic data only.
- Never use a real Telegram token, group, participant record, or production
  database in a test.
- Do not make network calls or start polling in tests.
- Test observable behavior, not implementation details.
- Avoid mocks unless a real external boundary requires one; prefer explicit
  fakes and injected values.
- Make time and randomness deterministic.
- Cover every changed behavior with a test.
- Use `tmp_path` for filesystem tests and `monkeypatch` for environment
  variables.
- Run tests from the repository root.

## OpenCode Assets

The project adopts OpenCode V2 project assets:

- `.opencode/agents/` for subagents.
- `.opencode/commands/` for reusable prompts.
- `.opencode/skills/<id>/SKILL.md` for workflows.
- `.opencode/opencode.jsonc` for permissions, references, and skills.
- `.opencode/glossary/es-MX.md` for Mexican Spanish terminology.

Assets are added in bounded tasks.
Do not assume a path exists until it is committed.
The current asset set is recorded in docs/tooling.md.

Configuration changes apply live.
Use `/reload` only when a full reload is needed.

Do not put secrets, model credentials, or live data in these files.
Do not copy upstream OpenCode rules that are specific to TypeScript, TUI,
desktop, plugins, or its monorepo.

## Review and Merge

Follow docs/development-workflow.md.

- Inspect the diff and actual check results.
- Verify the branch name, PR title, linked issue when required, and template.
- AI-assisted review is not independent human approval.
- Do not claim branch protection is enforced until verified.
- Do not bypass protections routinely.
- Do not enable automatic merging.
- Merging does not authorize deployment.

## Security

- Never read secrets, .env files, private keys, live databases,
  backups, or production logs.
- Use synthetic test data.
- Scope operations to the correct group and quiniela.
- Validate callbacks against stored state.
- Do not trust callback payloads as business records.
- Keep secrets and unnecessary personal data out of logs.
- Do not add deployment credentials to CI.

## Correctness

- Enforce uniqueness in storage.
- Commit final registration and assignments atomically.
- Handle repeated and concurrent actions safely.
- Persist state and announcement intent before sending.
- Recovery must not repeat draws or outcomes.
- Do not promise exactly-once Telegram delivery.
- Do not silently overwrite confirmed results.

## Local Checks

Run from the repository root:

- uv run --locked pytest -q
- uv run --locked ruff check quiniela_bot tests
- uv run --locked ruff format --check quiniela_bot tests
- git diff --check

For collection diagnostics:
- uv run --locked pytest --collect-only -q

Implementation tasks require tests for changed behavior.
Never claim a check passed unless it was executed.
Local checks do not prove GitHub CI passed.

## Release Gates

Before real-participant use:
- Approve retention and deletion.
- Demonstrate backup restore.
- Verify deployment isolation.
- Pass a private-group rehearsal.
- Accept the correction limitation explicitly or implement
  approved and tested correction behavior.

## Completion Summary

Report briefly:
1. Files changed.
2. Behavior or documentation added.
3. Actual checks and results.
4. Remaining blockers and next bounded action.