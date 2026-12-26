---
type: System
title: Seat usage
description: Seats are counted as active members, excluding pending invites.
tags:
  - billing
generated:
  by: process:velo-librarian
  at: 2026-10-26
---
Seats are counted as active members, excluding pending invites. The billing page shows usage against the plan's seat limit; the API exposes it on `GET /billing/seats`. Shipped from WEB-433 by the Velo agent.

## Timeline
- 2026-10-26: Seat usage shown on the billing page (Velo, PR #1869).
