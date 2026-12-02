---
name: Integration Tests
description: Use when testing SQLite transactions, Telegram handlers, registration capacity, persistence, recovery, or announcements. Covers real boundaries with synthetic data, concurrency checks, and restart behavior without network calls.
---

# Integration Tests

Read `docs/test-plan.md`, `docs/architecture.md`, and `tests/AGENTS.md` first.

Integration tests cover the boundaries that unit tests cannot: storage,
transactions, handlers, recovery, and announcement ordering. They still use
synthetic data and never contact Telegram or a production database.

## Storage and Transactions

- Use a file database under `tmp_path`; keep the schema creation path identical
  to production.
- Test that the business mutation, audit row, and announcement intent commit
  together.
- Force a failure and assert that no partial registration, draw, or outcome
  remains.
- Assert uniqueness and capacity in storage, not only in the handler.
- Reopen the database and verify the persisted state.

## Registration and Draw

- Register the exact capacity and assert the draw produced unique assignments
  for every participant.
- Attempt one registration beyond capacity and assert that nothing changed.
- Exercise non-power-of-two sizes, including three teams and 32 teams.
- For concurrency, start only the threads the contract needs. Use a
  `threading.Barrier` so requests collide, and assert the final state rather
  than timing. Do not use sleeps.
- Verify a repeated callback or retried draw does not redraw or duplicate
  assignments.

## Telegram Handlers

- Build the smallest synthetic `Update`, `Context`, or plain handler input the
  adapter needs. Do not start an `Application`, register polling, or open a
  socket.
- Replace delivery with an explicit recording fake that captures chat ID, text,
  buttons, and callback data.
- Assert authorization: current owner and administrators only, rechecked at
  confirmation, failing closed when lookup is unavailable.
- Assert that only the initiating administrator can confirm and that consumed,
  expired, or stale confirmations are rejected.
- Assert wrong-group and wrong-quiniela callbacks cannot mutate state.

## Announcements and Recovery

- Persist state and announcement intent before sending.
- After a simulated send failure, assert the business state is not rolled back
  and a retry does not repeat the mutation.
- Restart the application against the same database and verify pending
  announcements are retried and completed state is retained.
- Do not claim exactly-once Telegram delivery.

## Running

```text
uv run --locked pytest -q
uv run --locked pytest tests/test_<area>.py -q
```

Private-group rehearsal remains a manual release-gate check. Automated tests do
not replace it.
