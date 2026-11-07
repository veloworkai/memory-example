---
id: runbook-rotate-api-keys
title: "Runbook: rotate a customer API key"
tags: [runbook, support, api]
updated: 2026-10-19
---
Customers rotate keys without downtime: create the new key, deploy it, then revoke the old one. Both keys work in parallel for up to 24 hours. Support never sees a key value; see [[secrets-handling]].

## Timeline
- 2026-10-19: Written up after the third support question about it (Avi B, #support-escalations).
