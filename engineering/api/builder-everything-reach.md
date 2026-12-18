---
id: builder-everything-reach
title: "The builder's \"Everything\" reach is stored as no pick"
tags: [agents, builder, connectors, credentials, gotcha]
updated: 2026-12-18
sources:
  - https://github.com/veloworkai/velo/pull/280
  - https://github.com/veloworkai/velo/pull/279
---
In the agent builder, a connector with no resources picked means "reaches every resource, new ones included" and is shown as **Everything**. Ticking every box is the same setting and is stored as none picked (`reachesEverything`). So none picked and all picked are one state in `definition.context`.

**The last tick cannot be removed.** Since PR #279 (merged 2026-12-18), the builder refuses to untick the last ticked resource of a connector (`toggleReach` / `isLastTicked`, `utils/connectorReach.ts`) and disables that row's checkbox. A connector with a single resource has its one box disabled, since it already reaches everything. To reach none of a connector's resources, remove the connector. Reason: unticking the last one used to re-tick every box, silently widening the connector to Everything.

**Gotcha: at run time "Everything" grants nothing (on main as of 2026-12-18).** A run reads `definition.context` literally, so an authored agent on "Everything" for a connector gets nothing from it. `get_credential` answers "not granted" for every resource, and the first prompt lists no resources or credential names. Axioma's "Factory fix-and-PR" agent hit this: its only Google Cloud resource, `engens-prod`, holds the `gcp-bq-reader` credential, and the builder cannot store a single-resource connector as an explicit pick (ticking all of it collapses back to Everything). PR #280 proposes a fix: an authored agent that picks none of a granted connector's synced resources may read the credentials on any of them, with system agents unchanged. It was open at the time of writing, so check whether it merged before relying on either behaviour.

**Checkouts stay explicit.** Under Everything a run still checks out only the repository its trigger is about, not every repository the connector reaches, because cloning every repo on each run would be slow. A run checks out only the repositories ticked in the checklist, and with every one ticked it checks out none but the trigger's.

Related: [[trigger-follows-agent-reach]] (the trigger's scope follows this reach), [[connector-resource-ids-in-agent-definitions]] (which id a definition names a resource by).

## Timeline
- 2026-12-18: PR #279 merged: the last ticked resource of a connector is disabled and cannot be unticked (shahafa / Shahaf Shaked, [veloworkai/velo#279](https://github.com/veloworkai/velo/pull/279)).
- 2026-12-18: Run-time gap for the Everything reach described, with the Axioma agent as the case, and a fix (credentials for a whole-reached connector, a credential list in the first prompt, checkouts left explicit) proposed; PR open (shahafa, [veloworkai/velo#280](https://github.com/veloworkai/velo/pull/280)).
