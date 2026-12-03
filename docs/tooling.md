# Development Tooling

Status: Approved baseline; initial local checks passed; OpenCode assets and
GitHub automation adopted.

## 1. Python

Use Python 3.12 for development and deployment.

Verified local project interpreter: Python 3.12.10.
Reported existing OCI project interpreter: Python 3.12.13.

Exact patch-version alignment has not been established.
Deployment compatibility must be checked before release.

Do not replace global Windows Python or OCI system Python.

## 2. Dependency Management

Use:
- uv for project environment and dependency management.
- pyproject.toml for dependency declarations.
- uv.lock for resolved dependencies.
- .python-version for the project interpreter selection.
- .venv for the local environment.

Commit pyproject.toml, uv.lock, and .python-version.
Do not commit .venv.

Do not maintain requirements.txt independently.
Generate an export if another tool requires one.

## 3. Initial Dependencies

| Tool | Declared constraint | Locally resolved version |
|---|---|---|
| python-telegram-bot | ==22.8 | 22.8 |
| pytest | >=8,<9 | 8.4.2 |
| Ruff | >=0.11,<1 | 0.17.6 |

The lockfile is the authority for the complete resolved dependency set.

Use Python's standard-library sqlite3 module for the initial database
implementation. No separate SQLite package has been added.

Review dependency changes and rerun relevant checks before accepting
a lockfile update.

Do not upgrade the existing OCI bot through this project.

## 4. Project Layout

The initial application is an unpackaged project with:

- quiniela_bot/__init__.py
- tests/test_environment.py

No build backend or distribution configuration is required by the
current scaffold.

Application modules and product tests will be added incrementally.

## 5. Verified Commands

Run from the repository root in PowerShell:

- uv run --locked python --version
- uv run --locked pytest --collect-only -q
- uv run --locked pytest -q
- uv run --locked ruff check quiniela_bot tests
- uv run --locked ruff format --check quiniela_bot tests

Observed results:
- Python 3.12.10.
- Three tests collected.
- Three tests passed.
- Lint passed.
- Formatting passed.

## 6. Explicit Fix Commands

Use only when a relevant check reports a problem:

- uv run --locked ruff check tests/test_environment.py --select I --fix
- uv run --locked ruff format quiniela_bot tests

Review modifications after applying fixes.

## 7. Verification Boundaries

Current tests check:
- Python minor version.
- Application package import.
- Initial Telegram dependency version.

They do not verify:
- Configuration validation.
- Registration or drawing.
- Persistence or migrations.
- Authorization or confirmations.
- Telegram interaction.
- Deployment or recovery.

## 8. OpenCode Development Assets

The project adopts OpenCode V2 project assets:

- `.opencode/opencode.jsonc` for permissions, references, and skills.
- `.opencode/agents/` for subagents.
- `.opencode/commands/` for reusable prompts.
- `.opencode/skills/<id>/SKILL.md` for workflows.
- `.opencode/glossary/es-MX.md` for Mexican Spanish terminology.

Current assets:

- Agents: `reviewer` (read-only diff review) and `translator`
  (Mexican Spanish copy).
- Commands: `commit`, `check`, `deps`, `issues`, `learn`, `rmslop`,
  `spellcheck`, and `translate`.
- Skills: `pull-request`, `unit-tests`, `integration-tests`,
  `telegram-copy`, `release-gate`, and `opencode-config`.
- Glossary: `.opencode/glossary/es-MX.md`.

The configuration registers the upstream OpenCode repository as a reference,
not copied wholesale.
It pins no model; agents and commands inherit the session model.
TypeScript, TUI, desktop, plugin, and monorepo-specific rules do not apply.

Permissions deny reads and edits of `.env` files, databases, backups, logs,
and `data/`.
External directories require approval.
Read-only Git inspection, `uv sync --locked`, pytest, and Ruff are allowed.
Push, merge, PR creation, and repository operations use `ask`, so the owner can
approve a specific operation. A `deny` rule cannot be overridden by an approval
prompt.

Not adopted: upstream assets specific to Effect/TypeScript, TUI renderers,
focus states, RTL layout, Playwright component and e2e suites, and the sample
skill.
The upstream root `AGENTS.md` is not injected as project instructions; it stays
available through the reference.

Configuration changes apply live.
Use `/reload` only when a full reload is needed.

Assets are added in bounded tasks.
Absence of an asset path does not authorize inventing its contents.
No asset may contain secrets, model credentials, or live data.

## 9. GitHub Automation

Workflows in `.github/workflows/`:

| Workflow | Check name | Scope |
| --- | --- | --- |
| `ci.yml` | Python quality | Ruff lint, Ruff formatting, and pytest on Python 3.12 |
| `pr-standards.yml` | PR standards | Branch name, PR title, and linked issue |

Both run on pull requests targeting main.
Neither contains deployment steps, secrets, or credentials.
`pr-standards.yml` uses only shell and the GitHub-provided pull request fields,
so it adds no third-party action or dependency.

Issue templates live in `.github/ISSUE_TEMPLATE/`:
`bug-report.yml`, `feature-request.yml`, and `task.yml`.
Blank issues are disabled.
The PR template is `.github/pull_request_template.md`.

`PR standards` is not yet a required main-protection check.
Making it required needs a separate repository-settings approval.

## 10. Deployment Direction

Use a separate systemd service on OCI.

Service configuration, runtime user, paths, and deployment commands
remain unresolved.

Local setup success is not deployment approval.

## Document Boundary

This document records tooling and observed local checks.
It does not claim product implementation is complete.