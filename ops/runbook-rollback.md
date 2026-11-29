---
id: runbook-rollback
title: "Runbook: roll back a release"
tags: [runbook, releases]
updated: 2026-11-29
sources:
  - https://github.com/veloworkai/velo/pull/239
---
1. Re-run the `release` workflow with the previous tag. It takes about 6 minutes. Exception: a commit from before the Drizzle switch fails at the migrate step, because the migrate command is now `db:migrate:deploy`; see [[runbook-drizzle-migration-deploy]] for that rollback.
2. If the release ran a migration, check [[migration-approval]]: only reversible migrations can roll back this way.
3. Post in #incidents with what was rolled back and why.

## Timeline
- 2026-09-18: Added the migration check after the sessions rollback scare (Yossi M, #incidents).
- 2026-11-29: Noted that re-running the workflow on a pre-Drizzle commit fails at migrate (shahafa, [veloworkai/velo#239](https://github.com/veloworkai/velo/pull/239)).
