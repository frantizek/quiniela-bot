# Application Package Instructions

Read the root AGENTS.md first.
It remains authoritative for scope, authorization, security, and approvals.

## Domain Rules

- Do not calculate scores or interpret sporting rules.
- Administrators supply advancing and eliminated teams.
- Store outcomes and state transitions, not fixtures, brackets, or rankings.
- Persist assignments and confirmed outcomes.
  Never redraw, rewrite, or silently correct them.
- Scope every query and action to the correct group and quiniela.
- Enforce uniqueness and capacity in storage.
- Commit final registration and assignments atomically.
- Persist state and announcement intent before sending.
- Recovery must not repeat draws or outcomes.

## Authorization

- Verify the current Telegram group owner or administrator for every
  privileged action.
- Recheck authorization at confirmation.
- Fail closed when verification is unavailable.
- Only the initiating administrator may confirm.
- Reject consumed, expired, or stale confirmations.

## Language and Privacy

- Keep identifiers and developer comments in English.
- Use Mexican Spanish for actual Telegram messages and buttons.
- Do not log tokens, raw update payloads, or participant data beyond what
  is required for diagnosis.
- Do not read .env files, live databases, backups, or production logs.
