---
type: System
title: "Google Cloud connector: impersonation chain, read-only tools, alert webhook"
description: "As of PR #270 (merged to main 2026-12-13), Velo has a read-only Google Cloud connector (google_cloud)."
tags:
  - google-cloud
  - connectors
  - webhooks
  - security
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-12-13
sources:
  - resource: https://github.com/veloworkai/velo/pull/270
    title: veloworkai/velo#270
---
As of PR #270 (merged to `main` 2026-12-13), Velo has a read-only Google Cloud connector (`google_cloud`). Agents can read Cloud Monitoring alerts and alerting policies and Cloud Run, BigQuery and Cloud SQL logs, plus any Cloud Logging query, and an alert can start an agent. It is seeded as a `connectors` row by the idempotent migration `20261213065055_seed_google_cloud` (`LIVE`). There is no feature flag: it shows to every org and `CONNECTOR_FEATURE_FLAGS` is left empty (the first commit's subject mentions a flag, a later commit removed it). A deployment without the root credential shows the generic "Connector unavailable", and the api log says what the operator must add.

**Authentication: impersonation, no customer key.** Each org gets its own Google service account in Velo's project (the "principal"). The customer lets that principal impersonate a read-only service account of theirs. Every call runs through a chain of short-lived tokens: Velo root → the org's principal → the customer's service account.
- **Velo root** is the only stored credential (`GOOGLE_CLOUD_ROOT_CREDENTIALS` plus the principal project). It is a service-account key in dev. In SaaS it is meant to be workload identity federation from the ECS task role (`docs/infrastructure-aws.md`). It can create principals and mint their tokens and reads nothing of a customer's. `pnpm cli → google_cloud` loads it into `/global/google_cloud/`.
- **Per-org principal:** `velo-<25 hex of sha256(orgId)>@<principal project>`. The name is derived from the org id, never stored, and the account is never deleted, so a reconnect lands on the same account and the customer's grant still holds.
- **Tenant isolation:** another org typing the same customer service-account email cannot mint its token, because their chain runs through their own principal, which holds no grant.

**Tools** (`list_projects`, `list_alerts`, `get_alert`, `list_alert_policies`, `get_alert_policy`, `cloud_run_logs`, `bigquery_logs`, `cloud_sql_logs`, `search_logs`) are all `effect: 'read'` (see [mcp-tool-effect](/engineering/api/mcp-tool-effect.md)). Every tool refuses a `project_id` the connection was not given, before any call. Log filters are built server-side: values are quoted, clauses parenthesised, and the time window is always ANDed in (1h by default, capped at 7 days), so `search_logs` cannot widen the project or the window. Results are an allowlist projection with payloads cut at 4000 characters, and log payloads are kept out of the audit row (`auditRedact`).

**Alert trigger.** The customer adds a Cloud Monitoring Webhook notification channel pointing at `/webhooks/google_cloud?organizationId=…&auth_token=…` (Google's token authentication). `alertOpened` triggers an agent; `alertClosed` is drive-only. Both key a `ticket` artifact on the incident, so a close continues the run its open started. A delivery is accepted only with the org's secret (constant-time compare) and emitted only for a connected project; any other authentic delivery is acknowledged and dropped. `auth_token` is scrubbed from request logs (`shared/utils/log-scrub.ts`). The handler declares `customerEndpoint: true` and records `incident.<state>` deliveries for [connector-webhook-health](/engineering/api/connector-webhook-health.md).

**Before production.** Set up the workload identity federation config for `GOOGLE_CLOUD_ROOT_CREDENTIALS` and the principal project; the steps are in `docs/infrastructure-aws.md` and `prerequisites.md § Google Cloud`. The PR has no infra code changes.

**Gotcha: service-account quota.** A GCP project holds 100 service accounts by default, and one principal is created per org that opens the connect dialog. Raise the quota before about 80 orgs.

**Verification state at merge.** Unit tests passed (api 5612 with 1 skipped, frontend 1710). Live against a real GCP project, only loading the root key with the CLI and creating the org's principal by opening the dialog were done. Not yet verified: impersonating a customer service account, the log and alert reads, and a real alert delivery. Unverified assumptions: Cloud SQL's log names, the Cloud Monitoring Alerts API (in preview), and whether a webhook's `incident_id` matches the Alerts API's alert id.

## Timeline
- 2026-12-13: PR #270 opened and merged into `main` the same day: the connector, its impersonation chain, tools, alert webhook and seed migration. Recorded the before-production steps, the quota gotcha and what was not yet verified live (shahafa, [veloworkai/velo#270](https://github.com/veloworkai/velo/pull/270)).
