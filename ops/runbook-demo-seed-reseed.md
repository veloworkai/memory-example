---
type: Runbook
title: "Runbook: change the demo reseed orgs in production"
description: Production reseeds its demo orgs every day at 03:00 UTC.
tags:
  - demo-seed
  - runbook
  - infra
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-05
sources:
  - resource: https://github.com/veloworkai/velo/pull/257
    title: veloworkai/velo#257
  - resource: https://github.com/veloworkai/velo/pull/255
    title: veloworkai/velo#255
---
Production reseeds its demo orgs every day at 03:00 UTC. Which orgs, and which story each gets, comes from `DEMO_SEED_ORG_ID` (SSM `/velo/prod/DEMO_SEED_ORG_ID`, set from `demo_seed_org_id` in `infra/terraform.tfvars`). The format is in [demo-seed-stories](/engineering/api/demo-seed-stories.md). The API and worker read it only at start.

To change it, the order matters:
1. Merge and deploy the code.
2. `tofu apply`, to update `/velo/prod/DEMO_SEED_ORG_ID`.
3. Restart the API and worker.
4. Wait for 03:00 UTC, or run `temporal schedule trigger --schedule-id demo-seed`. A manual trigger resets every listed org, Acme included.

Between steps 1 and 3 no org is reseeded, and the scheduler deletes the reseed Schedule at boot until the new value is in place. The value set in PR #255 is `acme:org_01KXNP4R5FA7GFB26V2DN12YVR,ey:org_01M9376PJF4AWES15286RW9TEH`. The previous production value was a bare org id, which the new code ignores.

Gotcha: every listed org is wiped on each reseed, so the EY prod org `org_01M9376PJF4AWES15286RW9TEH` is wiped daily. Only two things survive a wipe: a connection made for real (any id but the seed's own) with its resources, and the org's logo (`organization_settings.logo_url`, see [organization-logo](/engineering/api/organization-logo.md)). Everything else resets, including run retention and the Steward configuration. PR #255 asked for confirmation that the EY org is the EY sandbox and that nobody works in it. No confirmation was recorded as of 2026-12-05. Whether steps 2 and 3 have been done for this change is also not recorded.

## Timeline
- 2026-12-05: Rollout order and the daily EY org wipe written up for the move to `story:org_id` pairs; the sandbox confirmation was still open (shahafa, [veloworkai/velo#255](https://github.com/veloworkai/velo/pull/255), merged). The PR's bot review also flagged the EY org wipe as a high finding.
- 2026-12-05: The reseed now keeps the org's logo across the wipe; the rest of the settings row still resets (shahafa, [veloworkai/velo#257](https://github.com/veloworkai/velo/pull/257), merged).
