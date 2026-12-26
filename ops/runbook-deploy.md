---
type: Runbook
title: "Runbook: production deploy"
description: Confirm main is green and no deploy-freeze is active.
tags:
  - runbook
  - releases
generated:
  by: process:velo-librarian
  at: 2026-10-01
---
1. Confirm `main` is green and no [deploy-freeze](/policies/deploy-freeze.md) is active.
2. Run the `release` workflow in [repo-infra](/engineering/infra/repo-infra.md) with the version tag.
3. Watch error rates in Sentry for 15 minutes ([vendor-sentry](/ops/vendor-sentry.md)).
4. Post the release notes link in #releases.

If anything regresses, follow [runbook-rollback](/ops/runbook-rollback.md). Pipeline details: [deploy-pipeline](/engineering/infra/deploy-pipeline.md).

## Timeline
- 2026-10-01: Updated for the Tuesday train (Maya R, #eng).
