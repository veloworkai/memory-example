---
type: Runbook
title: "Runbook: rotate a customer API key"
description: "Customers rotate keys without downtime: create the new key, deploy it, then revoke the old one."
tags:
  - runbook
  - support
  - api
generated:
  by: process:velo-librarian
  at: 2026-10-19
---
Customers rotate keys without downtime: create the new key, deploy it, then revoke the old one. Both keys work in parallel for up to 24 hours. Support never sees a key value; see [secrets-handling](/policies/secrets-handling.md).

## Timeline
- 2026-10-19: Written up after the third support question about it (Avi B, #support-escalations).
