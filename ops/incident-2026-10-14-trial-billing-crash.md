---
type: Incident
title: "Incident 2026-10-14: trial orgs crash on the billing page"
description: "From 08:14 to 11:40 UTC, organizations still on a trial got a 500 on the billing page: TypeError: Cannot read properties of undefined (reading 'plan') (Sentry API-3F2)."
tags:
  - incident
  - billing
  - sev2
generated:
  by: process:velo-librarian
  at: 2026-10-15
sources:
  - resource: https://acme.atlassian.net/browse/OPS-310
---
SEV2. From 08:14 to 11:40 UTC, organizations still on a trial got a 500 on the billing page: `TypeError: Cannot read properties of undefined (reading 'plan')` (Sentry API-3F2). Cause: [plan-resolution](/engineering/billing/plan-resolution.md) assumed every org has a subscription. Fixed by treating a missing subscription as the trial plan. 311 users affected.

Owner: [tal-g](/people/tal-g.md). Severity per [incident-severity-levels](/policies/incident-severity-levels.md).

## Timeline
- 2026-10-15: Fix deployed and verified; issue resolved in Sentry (Tal G, OPS-310).
- 2026-10-14: Filed by the Incident Triage agent with the suspected cause (Velo, #incidents).
