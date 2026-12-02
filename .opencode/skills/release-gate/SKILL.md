---
name: Release Gate
description: Use before real-participant use or a production deployment. Verifies retention, restore, deployment isolation, private-group rehearsal, and the correction limitation with actual evidence.
---

# Release Gate

Read `AGENTS.md`, `docs/test-plan.md`, `docs/runbook.md`, and
`docs/risks.md` first.

Passing CI or local tests does not approve real-participant use. Each gate needs
recorded evidence.

## Checklist

| Gate | Evidence required |
| --- | --- |
| Retention and deletion approved | Named decision in `docs/decisions.md` and the retention period |
| Backup restore demonstrated | Restore performed from a real backup into an isolated environment, with the verification steps and result |
| Deployment isolation verified | Separate systemd service, runtime user, paths, and no access to the existing bot |
| Private-group rehearsal passed | Scripted eight-team and three-team flows, cancellation, restart, and unauthorized actions |
| Correction limitation accepted or implemented | Explicit owner acceptance in `docs/decisions.md`, or approved and tested correction behavior |
| Secrets and live data excluded | No tokens, databases, backups, participant records, or production logs in the repository or CI |

## Procedure

1. List every gate and mark it `passed`, `failed`, or `unverified`.
2. Attach the evidence: command, environment, result, and date. Never infer a
   result from a different environment.
3. Stop on any `unverified` gate. Do not describe the release as ready.
4. Report the exact blockers and the smallest next action for each.

## Rules

- Do not perform deployment, infrastructure, or repository-setting changes
  without explicit owner approval.
- Do not use production data for the rehearsal. Use synthetic teams and
  participants.
- Do not promise exactly-once Telegram delivery.
- Do not bypass the correction limitation silently.

Return a short gate report, not a narrative.
