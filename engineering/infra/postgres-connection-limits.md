---
id: postgres-connection-limits
title: "Postgres connection limits"
tags: [infra, database, gotcha]
updated: 2026-11-01
---
Production Postgres allows 400 connections. Each API replica opens a pool of 20 and each worker replica 10. Scaling replicas without checking this caused [[incident-2026-10-30-db-connection-timeouts]]. A connection pooler is planned (conflicting reports: Yossi M says PgBouncer in transaction mode, the postmortem draft says RDS Proxy; not yet decided).

Owner: [[yossi-m]].

## Timeline
- 2026-11-01: Pooler options discussed in the postmortem; no decision (Yossi M, #incidents).
- 2026-10-30: Limit hit after worker scale-up (Velo, #incidents).
