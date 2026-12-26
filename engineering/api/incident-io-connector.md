---
type: System
title: incident.io connector
description: "As of PR #268 (merged to main 2026-12-11), the incident.io connector is a Tier 3 api-key connector, read-only (incident-io-connector-read-only)."
tags:
  - incident-io
  - connectors
  - webhooks
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-12-11
sources:
  - resource: https://github.com/veloworkai/velo/pull/268#issuecomment-7619980675
    title: veloworkai/velo#268
  - resource: https://github.com/veloworkai/velo/pull/268
    title: veloworkai/velo#268
---
As of PR #268 (merged to `main` 2026-12-11), the incident.io connector is a Tier 3 api-key connector, read-only ([incident-io-connector-read-only](/decisions/incident-io-connector-read-only.md)). Each customer creates a `Velo` organisation API key and one webhook endpoint in their own incident.io org and pastes the key and the endpoint's signing secret (`whsec_…`) into the installer. Per-org values are stored in Infisical at `/organizations/<orgId>/incident_io/`: `INCIDENT_IO_API_KEY` and `INCIDENT_IO_WEBHOOK_SECRET`. There are no `/global/incident_io/` entries. It is seeded as a `connectors` row (`incident_io`, category `observability`, `LIVE`) by an idempotent migration.

**Webhook.** The endpoint URL is `<OAUTH_REDIRECT_BASE>/webhooks/incident_io?organizationId=<orgId>`; the tenant comes from that parameter, which must look like a WorkOS org id because it becomes part of the vault path (anything else is a `bad_request` before a vault read). Each delivery is verified with Standard Webhooks (Svix) HMAC-SHA256 against that org's own secret, reading the `webhook-*` or `svix-*` headers; a stale timestamp is refused, and a delivery signed with another org's secret is a 401. The secret is read through the per-process cache first; when missing or failing, it is re-read once past the cache so a connect or reconnect on another replica takes effect at once, at most once per 30 s per org. An authentic delivery of a type Velo does not handle gets a 200 on purpose (the endpoint subscribes to all events, so a type handled later needs no reconfiguration), and it is still recorded for [connector-webhook-health](/engineering/api/connector-webhook-health.md).

**Plans and permissions.** Built for the Team plan, the lowest with an API (Basic has none). Private incidents need Pro and the key's View all incident data permission (`global_access` role); without it the connector still connects and the drawer notes it cannot see private incidents, alerts or escalations. Alerts, escalations and the on-call tools need the On-call add-on; those reads turn a 403 (or a 404 from a list) into a message that On-call is off or the key lacks its permissions. View data alone serves incident, catalog, alert and escalation reads; only the on-call and schedule reads need On-call roles. Setup steps: [incident-io-setup](/ops/incident-io-setup.md). Events: [incident-io-events](/engineering/api/incident-io-events.md).

**Verification state.** The author tested it live against an incident.io org end to end (connect, a Svix test event, incident declared, status change, follow-up, close, an escalation routed to its incident's run, an alert fired and resolved), and with a key reduced to View data only. A private incident (Pro) was not exercised live. The full `src/connectors` test run had 4 timeouts under dev-stack load (`run-targets`, `connectors.dao`, `download-attachment`); each file passes alone. The automated review at merge found only low-severity points: the per-org fresh-secret throttle is set before the read, so a forged request can delay a legitimate delivery for up to 30 s (Svix retries recover it); `webhook_event_types` has no key cap; and `InstallerGuide` list keys come from step text, so identical steps give duplicate React keys.

## Timeline
- 2026-12-11: PR #268 proposes the connector; design and plan behaviour recorded from its docs, with live tests against an incident.io org reported by the author, including a View-data-only key. Private incidents (Pro) not exercised live (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
- 2026-12-11: PR #268 merged into `main`. Recorded the test-run timeouts and the review's low findings (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268); review by velo-github-connector[bot], [comment](https://github.com/veloworkai/velo/pull/268#issuecomment-7619980675)).
