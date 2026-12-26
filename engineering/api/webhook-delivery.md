---
type: System
title: Webhook delivery
description: Outbound webhooks are queued and sent by the delivery worker.
tags:
  - api
  - webhooks
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-10-30
---
Outbound webhooks are queued and sent by the delivery worker. Failures retry with exponential backoff for 24 hours, then the endpoint is marked failing and the customer is emailed. Each payload is signed with the endpoint's secret.

Owner: [dana-k](/people/dana-k.md). Customer-facing steps: [runbook-webhook-redelivery](/ops/runbook-webhook-redelivery.md). Mobile push uses a separate path, see [mobile-release-process](/ops/mobile-release-process.md).

## Timeline
- 2026-10-30: Ownership moved to Dana K (Maya R, #eng).
- 2026-10-25: Exponential backoff shipped (Noa S, PR #938).
