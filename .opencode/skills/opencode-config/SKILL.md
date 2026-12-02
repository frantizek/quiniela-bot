---
name: OpenCode Config
description: Use when adding or changing this repository's OpenCode agents, commands, skills, permissions, or references. Covers the V2 layout, rule ordering, frontmatter, discovery, reload behavior, and common V1 mistakes.
---

# Maintaining OpenCode Assets

This project uses OpenCode V2 project assets.

```text
.opencode/
├── opencode.jsonc
├── agents/<id>.md
├── commands/<id>.md
├── skills/<id>/SKILL.md
└── glossary/es-MX.md
```

Read `AGENTS.md` and `docs/tooling.md` before editing.

## Configuration

- Use `permissions`, `agents`, `commands`, `skills`, and `references`.
- Do not use V1 names: `permission`, `bash`, `task`, `agent/`, `command/`,
  `tools`, `disable`, `maxSteps`, or `temperature`.
- Permission rules are ordered and the last match wins. Put broad rules first
  and exceptions after.
- Use `external_directory` to control paths outside the project.
- Set `effect` to `allow`, `deny`, or `ask`.
- A `deny` cannot be overridden by an approval prompt. Use `ask` when the user
  should be able to approve a one-off operation.
- Do not pin a model unless the owner approves one. Agents and commands inherit
  the session model.

## Agents

- Files live in `.opencode/agents/<id>.md`.
- Frontmatter accepts `description`, `mode`, `model`, `permissions`, `steps`,
  and `hidden`.
- Put the system prompt in the Markdown body, not in `system`.
- Use `mode: subagent` for helpers that only run in a child session.
- Subagents use their own permissions, not a subset of the parent's.

## Commands

- Files live in `.opencode/commands/<id>.md` and become `/<id>`.
- Frontmatter accepts `description`, `agent`, `model`, `subagent`, and
  `subtask` (deprecated).
- The body is the template. Do not put `template` in Markdown frontmatter.
- `$ARGUMENTS`, `$1`, and higher positions expand before submission.
- Shell blocks run outside the tool permission flow. Use them only for trusted,
  read-only commands, and never with untrusted arguments.
- Do not add a command that commits, pushes, or opens a PR without explicit
  approval.

## Skills

- The ID comes from the directory name, not the frontmatter `name`.
- Include a clear `description` or the model will not discover the skill.
- Supporting files go beside `SKILL.md`.
- Use `metadata.opencode/autoinvoke: false` only for a skill that must be loaded
  explicitly.

## References

- Register upstream OpenCode under `references.opencode`.
- Treat it as general guidance, not project authority.
- Do not copy rules specific to TypeScript, TUI, desktop, plugins, or its
  monorepo.
- References do not grant extra permissions.

## Validation

1. Confirm the JSONC parses.
2. Confirm the asset appears after saving. Configuration and assets reload live;
   use `/reload` only when discovery is stale.
3. Confirm a subagent cannot edit files when it should be read-only.
4. Confirm no rule grants access to `.env` files, databases, backups, or logs.
5. Update `docs/tooling.md` when the asset set changes.

Do not put secrets, model credentials, or live data in any asset.
