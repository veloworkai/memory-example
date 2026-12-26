---
type: Runbook
title: "incident.io setup: customer steps and gotchas"
description: "As of PR #268 (merged to main 2026-12-11), a customer connects incident.io with an API key and one webhook endpoint."
tags:
  - incident-io
  - connectors
  - ops
  - setup
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-11
sources:
  - resource: https://github.com/veloworkai/velo/pull/268
    title: veloworkai/velo#268
---
As of PR #268 (merged to `main` 2026-12-11), a customer connects incident.io with an API key and one webhook endpoint. Requires the Team plan or above; the installer dialog shows these steps with the org's own webhook URL filled in. There is no operator-side (CLI) setup.

1. **Settings → API keys:** add a key named `Velo` with **View data** and **View catalog**, plus **View on-call resources** and **Read schedules** with the On-call add-on, and **View all incident data** on Pro. Leave every other permission off, every Edit and Create one included.
2. **Settings → Webhooks:** add **one** endpoint at `<OAUTH_REDIRECT_BASE>/webhooks/incident_io?organizationId=<orgId>`.
3. Leave the event types empty so it receives every event, or select the group `public_incident` (with On-call also `public_alert` and `public_escalation`, and on Pro the `private_` form of each). Velo answers 200 to a type it does not handle.
4. Paste the API key and the endpoint's signing secret (`whsec_…`) into the installer. Install reads `GET /v1/identity`, so a wrong key is refused at connect.

Gotcha: create only **one** endpoint. A second endpoint has its own signing secret, and its deliveries are refused.

Gotcha: to test the endpoint, send an example of an event Velo does **not** handle. An example of a handled one passes verification and starts a run on ids that do not exist. The test event is recorded, so it clears the card's no-delivery hint ([connector-webhook-health](/engineering/api/connector-webhook-health.md)).

How it works: [incident-io-connector](/engineering/api/incident-io-connector.md). Why the key is view-only: [incident-io-connector-read-only](/decisions/incident-io-connector-read-only.md).

## Timeline
- 2026-12-11: PR #268 documents the customer setup in `prerequisites.md` (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
- 2026-12-11: PR #268 merged into `main`; the setup is live (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
