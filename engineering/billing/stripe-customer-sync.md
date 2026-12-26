---
type: System
title: Stripe customer sync
description: Every org has one Stripe customer, created lazily on first checkout and stored as orgs.stripe_customer_id.
tags:
  - billing
  - payments
  - integration
generated:
  by: process:velo-librarian
  at: 2026-11-07
---
Every org has one Stripe customer, created lazily on first checkout and stored as `orgs.stripe_customer_id`. A webhook keeps subscription state in sync. **Gotcha:** a customer deleted in the Stripe dashboard leaves a dangling id, and the next charge fails with `No such customer`. Re-create the customer from the admin console.

Owner: [tal-g](/people/tal-g.md), backup [noa-s](/people/noa-s.md). Vendor: [vendor-stripe](/ops/vendor-stripe.md).

## Timeline
- 2026-11-07: "No such customer" error triaged (Sentry API-3K1); dangling-id gotcha recorded (Velo, #incidents).
