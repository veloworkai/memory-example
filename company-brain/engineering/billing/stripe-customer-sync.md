---
id: stripe-customer-sync
title: "Stripe customer sync"
tags: [billing, payments, integration]
updated: 2026-11-07
---
Every org has one Stripe customer, created lazily on first checkout and stored as `orgs.stripe_customer_id`. A webhook keeps subscription state in sync. **Gotcha:** a customer deleted in the Stripe dashboard leaves a dangling id, and the next charge fails with `No such customer`. Re-create the customer from the admin console.

Owner: [[tal-g]], backup [[noa-s]]. Vendor: [[vendor-stripe]].

## Timeline
- 2026-11-07: "No such customer" error triaged (Sentry API-3K1); dangling-id gotcha recorded (Velo, #incidents).
