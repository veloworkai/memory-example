---
id: plan-resolution
title: "How an organization’s plan is resolved"
tags: [billing, architecture]
updated: 2026-10-15
---
`resolvePlan(org)` in `src/billing/plan.ts` returns the org's active subscription plan, or the trial plan when the org has no subscription. **Gotcha:** never read `org.subscription.plan` directly; a trial org has no subscription. That is exactly what caused [[incident-2026-10-14-trial-billing-crash]].

Owner: [[tal-g]]. Related: [[seat-usage]], [[stripe-customer-sync]].

## Timeline
- 2026-10-15: Trial fallback added (Tal G, OPS-310).
