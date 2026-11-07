---
id: webhook-delivery
title: "Webhook delivery"
tags: [api, webhooks, architecture]
updated: 2026-10-30
---
Outbound webhooks are queued and sent by the delivery worker. Failures retry with exponential backoff for 24 hours, then the endpoint is marked failing and the customer is emailed. Each payload is signed with the endpoint's secret.

Owner: [[dana-k]]. Customer-facing steps: [[runbook-webhook-redelivery]]. Mobile push uses a separate path, see [[mobile-release-process]].

## Timeline
- 2026-10-30: Ownership moved to Dana K (Maya R, #eng).
- 2026-10-25: Exponential backoff shipped (Noa S, PR #938).
