---
type: System
title: How an organization’s plan is resolved
description: resolvePlan(org) in src/billing/plan.ts returns the org's active subscription plan, or the trial plan when the org has no subscription.
tags:
  - billing
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-10-15
---
`resolvePlan(org)` in `src/billing/plan.ts` returns the org's active subscription plan, or the trial plan when the org has no subscription. **Gotcha:** never read `org.subscription.plan` directly; a trial org has no subscription. That is exactly what caused [incident-2026-10-14-trial-billing-crash](/ops/incident-2026-10-14-trial-billing-crash.md).

Owner: [tal-g](/people/tal-g.md). Related: [seat-usage](/engineering/billing/seat-usage.md), [stripe-customer-sync](/engineering/billing/stripe-customer-sync.md).

## Timeline
- 2026-10-15: Trial fallback added (Tal G, OPS-310).
