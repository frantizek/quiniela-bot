---
description: Translate user-facing copy into Mexican Spanish
---

Use the `translator` subagent to translate the requested content into Mexican
Spanish.

Scope:

- Translate Telegram messages, buttons, and user-facing labels only.
- Do not translate documentation, code comments, identifiers, enum values,
  commands, paths, logs, or configuration.
- Preserve placeholders, Markdown, and user-supplied names.

If the request names a file or a diff, pass only the user-facing strings to the
translator. If the target text is unclear, ask before translating.

$ARGUMENTS
