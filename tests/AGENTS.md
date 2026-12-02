# Test Instructions

Read the root AGENTS.md first.
It remains authoritative for scope, security, and approvals.

## Test Data

- Use synthetic data only.
- Never use a real Telegram token, group, participant record, or production
  database.
- Do not make network calls or start polling in tests.
- Do not read .env files, backups, or production logs.
- Redact identifiers from any committed fixture.

## Test Behavior

- Test observable behavior, not implementation details.
- Avoid mocks unless a real external boundary requires one.
  Prefer explicit fakes and injected values.
- Make time, randomness, and identifiers deterministic.
- Use pytest `tmp_path` for filesystem tests.
- Use `monkeypatch` for environment variables.
- Cover every changed behavior with at least one test.
- Do not duplicate production logic in a test.

## Running Tests

Run from the repository root:

```text
uv run --locked pytest -q
```

For collection diagnostics:

```text
uv run --locked pytest --collect-only -q
```

Never claim a test passed unless it was executed.
