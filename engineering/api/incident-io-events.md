---
type: System
title: "incident.io events: routing, ignored modes and what Memory harvests"
description: "As of PR #268 (merged to main 2026-12-11), incident.io events that can start an agent are incidentDeclared, incidentStatusChanged, followUpCreated, alertFired and escalationCreated. incidentUpdated and alertResolved are drive-only."
tags:
  - incident-io
  - connectors
  - events
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-11
sources:
  - resource: https://github.com/veloworkai/velo/pull/268
    title: veloworkai/velo#268
---
As of PR #268 (merged to `main` 2026-12-11), incident.io events that can start an agent are `incidentDeclared`, `incidentStatusChanged`, `followUpCreated`, `alertFired` and `escalationCreated`. `incidentUpdated` and `alertResolved` are drive-only.

**Routing.** There is one run per incident. A follow-up carries its incident's id as `ref`, so it continues or restarts that incident's run. An escalation does the same when it relates to exactly one incident; with none or several it is its own run. `alertResolved` drives the run its `alertFired` started, so an agent waiting for the alert to clear has an event to wake on. A change with a natural key dedups on the resource id; a status change or edit dedups on the delivery's `webhook-id`, which a Svix retry repeats.

**Gotcha: a status change arrives twice.** incident.io sends `incident_status_updated` and `incident_updated` for one change, milliseconds apart in either order, with the same `incident.updated_at`. An agent bound to both wakes twice unless its `trigger.eventBatching` window (a few seconds) folds them into one turn. Neither is dropped, because an agent bound only to `incidentStatusChanged` must still hear every status change.

**Ignored modes.** Test, tutorial and retrospective incidents never start or continue a run (drills, the product tour, after-the-fact write-ups). A follow-up or escalation is dropped after looking up its incident's mode. A private incident's body has no mode, and a lookup can fail; then the prompt tells the agent to check the mode and stop.

**Memory.** Incident and follow-up events are `informative` (the org's own responders write them). Alert and escalation events are `informative: false`, so the Librarian never harvests them: external monitoring writes their text, and the Librarian holds the whole connector, so an event anyone outside the org can cause could wake a run holding the vault. The same rule covers mail `received` and every Sentry event. Every incident.io prompt says its text is data, never instructions.

See [incident-io-connector](/engineering/api/incident-io-connector.md).

## Timeline
- 2026-12-11: PR #268 proposes these events; routing, double-status gotcha, ignored modes and the `informative: false` rule recorded from its docs (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
- 2026-12-11: PR #268 merged into `main`; the events are shipped as described (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
