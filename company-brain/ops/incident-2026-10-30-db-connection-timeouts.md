---
id: incident-2026-10-30-db-connection-timeouts
title: "Incident 2026-10-30: database connection timeouts"
tags: [incident, database, sev1]
updated: 2026-11-01
---
SEV1 for 22 minutes. The API exhausted Postgres connections after a deploy doubled worker replicas (`connect ETIMEDOUT`, Sentry API-2ZQ, regressed). Mitigated by scaling workers back. Follow-up is the pooler work in [[postgres-connection-limits]].

## Timeline
- 2026-11-01: Postmortem held; action items tracked in OPS-313 (Yossi M, #incidents).
- 2026-10-30: Regression detected and triaged (Velo, #incidents).
