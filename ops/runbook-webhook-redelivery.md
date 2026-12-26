---
type: Runbook
title: "Runbook: redeliver customer webhooks"
description: When a customer reports missing webhooks.
tags:
  - runbook
  - api
  - webhooks
generated:
  by: process:velo-librarian
  at: 2026-11-06
---
When a customer reports missing webhooks:
1. Find the endpoint in the admin console and check its last 50 delivery attempts.
2. If deliveries failed with 5xx, the customer's endpoint was down: use **Redeliver since** with the outage start time.
3. If there are no attempts at all, check the delivery worker's queue depth (see [webhook-delivery](/engineering/api/webhook-delivery.md)).

Retries use exponential backoff for 24 hours before giving up.

## Timeline
- 2026-11-06: Umbrella Corp escalation in progress; step 3 added (Avi B, #support-escalations).
- 2026-10-25: Backoff shipped (Noa S, PR #938).
