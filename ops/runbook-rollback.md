---
id: runbook-rollback
title: "Runbook: roll back a release"
tags: [runbook, releases]
updated: 2026-09-18
---
1. Re-run the `release` workflow with the previous tag. It takes about 6 minutes.
2. If the release ran a migration, check [[migration-approval]]: only reversible migrations can roll back this way.
3. Post in #incidents with what was rolled back and why.

## Timeline
- 2026-09-18: Added the migration check after the sessions rollback scare (Yossi M, #incidents).
