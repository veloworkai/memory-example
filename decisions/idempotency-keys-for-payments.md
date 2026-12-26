---
type: Decision
title: Idempotency keys on POST /payments
description: Every POST /payments must carry an Idempotency-Key header.
tags:
  - payments
  - api
generated:
  by: process:velo-librarian
  at: 2026-10-21
sources:
  - resource: https://github.com/acme/api/pull/927
    title: acme/api#927
---
Every `POST /payments` must carry an `Idempotency-Key` header. The API stores the key with the response for 24 hours and replays the stored response for a repeat key. A request without the header is rejected with 400.

Owner: [noa-s](/people/noa-s.md). Interacts with [stripe-customer-sync](/engineering/billing/stripe-customer-sync.md), which passes the same key through to Stripe.

## Timeline
- 2026-10-21: Shipped behind no flag after review asked for a test on the replay path (Noa S, PR #927).
- 2026-10-09: Two duplicate charges from client retries triggered the decision (Tal G, #payments).
