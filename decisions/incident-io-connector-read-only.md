---
type: Decision
title: The incident.io connector is read-only
description: "Decision: the incident.io connector cannot write."
tags:
  - incident-io
  - connectors
  - decision
  - security
generated:
  by: process:velo-librarian
  at: 2026-12-11
sources:
  - resource: https://github.com/veloworkai/velo/pull/268
    title: veloworkai/velo#268
---
Decision: the incident.io connector cannot write. Its 13 tools are all GET reads (incidents, updates, timeline, follow-ups, config, catalog, alerts, escalations, who is on call). The reason given: incident.io is where an organisation runs live incident response and on-call, and an agent that declared, edited, resolved or paged there would act on live response while Velo has no per-action approval a call could wait on.

It is enforced in two places, not by tool discipline alone. Every `@McpTool` is a read. `IncidentIoWebClient` has only GET and refuses any path outside `INCIDENT_IO_READ_PATHS` (or one id below such a path) before the key is loaded. The install guide also asks for a key with view and read permissions only, so incident.io refuses a write too. Status: shipped; PR #268 was merged to `main` on 2026-12-11.

See [incident-io-connector](/engineering/api/incident-io-connector.md), [incident-io-setup](/ops/incident-io-setup.md).

## Timeline
- 2026-12-11: PR #268 proposes a read-only incident.io connector with GET-only client and path allowlist (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
- 2026-12-11: PR #268 merged into `main`, so the read-only design is shipped (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
