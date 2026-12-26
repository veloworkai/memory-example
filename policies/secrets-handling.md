---
type: Policy
title: Secrets handling
description: Secrets live in the vault, never in code, tickets, Slack or this vault.
tags:
  - policy
  - security
generated:
  by: process:velo-librarian
  at: 2026-09-09
---
Secrets live in the vault, never in code, tickets, Slack or this vault. Live production credentials are never on laptops. A leaked secret is rotated immediately and reported in #security.

## Timeline
- 2026-09-09: Reworded after a token was pasted in a ticket (Maya R, #security).
