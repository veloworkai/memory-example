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

**Select none.** Since PR #280 the resource checklist has a **Select none** button. Every box then shows unticked until the first tick, which keeps that one alone; nothing is stored until then, so saving without ticking leaves the connector on Everything.

**At run time "Everything" now grants credentials (PR #280, merged 2026-12-18).** Before, a run read `definition.context` literally, so an authored agent on "Everything" got nothing from the connector: `get_credential` answered "not granted" and the first prompt listed no resources or credential names. Axioma's "Factory fix-and-PR" agent hit this: its only Google Cloud resource, `engens-prod`, holds the `gcp-bq-reader` credential, and the builder cannot store a single-resource connector as an explicit pick (ticking all of it collapses back to Everything). Now an authored agent that picks none of a granted connector's synced resources may read the credentials on any of them (`connectorsReachedWhole`, `connectors/shared/persistence/whole-reach.ts`); once it picks some, only the picked ones. The first prompt lists that connector's resources that carry a credential, without listing every repo or channel. System agents are unchanged: their definitions are Velo's code, and the Steward is granted whole platforms.

**Checkouts stay explicit.** Under Everything a run still checks out only the repository its trigger is about, not every repository the connector reaches, because cloning every repo on each run would be slow. A run checks out only the repositories ticked in the checklist, and with every one ticked it checks out none but the trigger's. The checklist's info tip says so.

Related: [[trigger-follows-agent-reach]] (the trigger's scope follows this reach), [[connector-resource-ids-in-agent-definitions]] (which id a definition names a resource by).

## Timeline
- 2026-12-18: PR #279 merged: the last ticked resource of a connector is disabled and cannot be unticked (shahafa / Shahaf Shaked, [veloworkai/velo#279](https://github.com/veloworkai/velo/pull/279)).
- 2026-12-18: Run-time gap for the Everything reach described, with the Axioma agent as the case, and a fix (credentials for a whole-reached connector, a credential list in the first prompt, checkouts left explicit) proposed; PR open (shahafa, [veloworkai/velo#280](https://github.com/veloworkai/velo/pull/280)).
- 2026-12-18: PR #280 merged into main at 16:57 UTC: Everything now grants credentials to authored agents, the first prompt lists credentialed resources, checkouts stay explicit, and the checklist gains Select none (shahafa / Shahaf Shaked, [veloworkai/velo#280](https://github.com/veloworkai/velo/pull/280)).
