---
description: Check changed Markdown for spelling and grammar errors
---

Inspect Markdown files changed on this branch:

```text
git diff --name-only origin/main...HEAD -- "*.md" "*.mdx"
```

Read the changed lines and report spelling and grammar errors.

Apply these rules:

- Leave code spans, fenced code blocks, commands, paths, URLs, identifiers, and
  enum values unchanged.
- Keep documentation in English.
- Keep user-facing Telegram copy in Mexican Spanish.
- Do not rewrite style or content beyond correcting errors.

Do not edit files unless the user asks. List each correction with its file and
line.
