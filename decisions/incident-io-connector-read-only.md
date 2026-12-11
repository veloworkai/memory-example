---
id: incident-io-connector-read-only
title: "The incident.io connector is read-only"
tags: [incident-io, connectors, decision, security]
updated: 2026-12-11
sources:
  - https://github.com/veloworkai/velo/pull/268
---
Decision: the incident.io connector cannot write. Its 13 tools are all GET reads (incidents, updates, timeline, follow-ups, config, catalog, alerts, escalations, who is on call). The reason given: incident.io is where an organisation runs live incident response and on-call, and an agent that declared, edited, resolved or paged there would act on live response while Velo has no per-action approval a call could wait on.

It is enforced in two places, not by tool discipline alone. Every `@McpTool` is a read. `IncidentIoWebClient` has only GET and refuses any path outside `INCIDENT_IO_READ_PATHS` (or one id below such a path) before the key is loaded. The install guide also asks for a key with view and read permissions only, so incident.io refuses a write too. Status: as of PR #268 (open, not yet merged when recorded).

See [[incident-io-connector]], [[incident-io-setup]].

## Timeline
- 2026-12-11: PR #268 proposes a read-only incident.io connector with GET-only client and path allowlist (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
