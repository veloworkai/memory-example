---
id: runbook-deploy
title: "Runbook: production deploy"
tags: [runbook, releases]
updated: 2026-10-01
---
1. Confirm `main` is green and no [[deploy-freeze]] is active.
2. Run the `release` workflow in [[repo-infra]] with the version tag.
3. Watch error rates in Sentry for 15 minutes ([[vendor-sentry]]).
4. Post the release notes link in #releases.

If anything regresses, follow [[runbook-rollback]]. Pipeline details: [[deploy-pipeline]].

## Timeline
- 2026-10-01: Updated for the Tuesday train (Maya R, #eng).
