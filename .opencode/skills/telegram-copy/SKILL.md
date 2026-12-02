---
name: Telegram Copy
description: Use when writing or reviewing Telegram messages, buttons, confirmations, and errors. Covers Mexican Spanish, the es-MX glossary, the open tone decision, safe rendering of user names, and concise wording.
---

# Telegram Copy

Read `AGENTS.md`, `docs/user-flows.md`, and
`.opencode/glossary/es-MX.md` first.

## Rules

- Documentation, identifiers, and comments stay in English.
- Actual Telegram messages, buttons, and labels use Mexican Spanish.
- Prefer Mexican usage over Peninsular or neutral Latin American wording.
- Keep buttons short: one to three words, verb first.
- Prefer impersonal or imperative phrasing. Do not choose between `tú` and
  `usted` until O-008 is resolved.
- Do not add emojis unless the owner approves them.
- Do not promise outcomes, fairness, or exactly-once delivery.

## What to Preserve

- User-supplied team and participant names.
- Commands, callback data, usernames, and numeric IDs.
- Placeholders such as `{team}` and Markdown or HTML formatting.
- Enum identifiers used internally. Translate only their display label.

## Message Shape

- State what happened first, then the next step.
- Name the quiniela when more than one could be confused.
- For confirmations, name the action, the affected teams, and whether it can be
  undone. Do not imply undo exists.
- For rejections, explain the cause and the valid next action. Do not expose
  internal errors, IDs, or stack traces.
- For capacity, state the limit and that registration is closed.
- For draw completion, state that assignments are final and cannot be redrawn.

## Safety

- Escape user-controlled names for the parse mode in use. Never build raw HTML
  from a team or participant name.
- Keep tokens, chat IDs, and raw update payloads out of user-facing text.
- Avoid anglicisms when a common Mexican Spanish term exists. Use
  `administrador`, not `admin`; `sorteo` or `asignación`, not `draw`.

## Review

- Read the message as a group member who did not see the command.
- Check that every button says what happens when pressed.
- Check that the message does not contradict `docs/user-flows.md`.
- Return the final copy only, unless the user asks for alternatives.
