---
name: Unit Tests
description: Use when writing, reviewing, or fixing pytest unit tests for domain logic. Covers pytest structure, synthetic data, deterministic time and randomness, SQLite fixtures, table-driven tests, and the local commands.
---

# Unit Tests

Read the root `AGENTS.md` Testing section and `tests/AGENTS.md` first.

## What to Test

- Test observable behavior and business rules, not private attributes or call
  order.
- Cover the changed behavior, including rejection paths.
- Use `docs/test-plan.md` for the required scenarios.
- One test should fail for one reason.

## Data and Boundaries

- Use synthetic participants, teams, groups, and identifiers.
- Never use a real Telegram token, chat ID, participant record, or production
  database.
- Make no network calls and do not start polling.
- Prefer plain functions and explicit fakes over `unittest.mock`.
  Use a mock only at a real external boundary such as Telegram delivery.
- Do not duplicate production logic in the test.

## Determinism

- Inject the clock instead of calling `datetime.now()` in the code under test.
- Inject or seed randomness. Use `random.Random(seed)` when a test needs a
  deterministic sequence.
- Never assert on wall-clock speed.
- Do not use `time.sleep` or poll for state. Advance an injected clock instead.
- Keep confirmation expiration tests boundary-exact: just before, at, and after
  ten minutes.

## pytest Conventions

- Use `tmp_path` for filesystem tests and SQLite files.
- Use `monkeypatch` for environment variables.
- Use `pytest.mark.parametrize` for boundary tables such as 1, 2, 3, 8, 32, and
  33 teams.
- Use `pytest.raises(..., match=...)` for expected failures.
- Use `caplog` only for behavior that is genuinely part of the contract.
- For an `async def` handler, call it with `asyncio.run(...)` or test the plain
  function it delegates to. Do not add an async test plugin without an approved
  dependency change.

## SQLite

- Open a file database under `tmp_path` when multiple connections are needed.
- Enable `PRAGMA foreign_keys = ON` in tests that depend on constraints.
- In-memory databases are acceptable only when the test uses a single
  connection.
- Assert that failed transactions leave no partial rows.

## Running

From the repository root:

```text
uv run --locked pytest -q
uv run --locked pytest tests/test_<area>.py -q
```

For collection diagnostics:

```text
uv run --locked pytest --collect-only -q
```

No test passed unless it was executed.
