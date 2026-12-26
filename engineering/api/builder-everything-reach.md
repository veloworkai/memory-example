---
type: System
title: The builder's "Everything" reach is stored as no pick
description: In the agent builder, a connector with no resources picked means "reaches every resource, new ones included" and is shown as Everything.
tags:
  - agents
  - builder
  - connectors
  - credentials
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/284
    title: veloworkai/velo#284
  - resource: https://github.com/veloworkai/velo/pull/280
    title: veloworkai/velo#280
  - resource: https://github.com/veloworkai/velo/pull/279
    title: veloworkai/velo#279
---
In the agent builder, a connector with no resources picked means "reaches every resource, new ones included" and is shown as **Everything**. Ticking every box is the same setting and is stored as none picked (`reachesEverything`). So none picked and all picked are one state in `definition.context`.

**No box is ever disabled (PR #284, merged 2026-12-18).** PR #279 had made the builder refuse to untick the last ticked resource of a connector (`toggleReach` / `isLastTicked`, `utils/connectorReach.ts`) and disable that row's checkbox, because unticking the last one used to re-tick every box and silently widen the connector to Everything. That looked broken (a greyed tick you could not clear), so #284 removed it: unticking the last ticked box now clears the list exactly as **Select none** does, with every box unticked and nothing stored until a tick. Saving without ticking leaves the connector on Everything. Because an empty pick reads as every resource, a person must not take an empty list for "reaches none"; to reach none of a connector's resources, remove the connector.

**Buttons.** **Select none** shows while every box is ticked; **Select all** shows whenever not every box is ticked (some ticked, or none). Before #284, with some ticked no button showed, so going back to every resource meant ticking the rest one by one. Select none was added in PR #280.

**At run time "Everything" now grants credentials (PR #280, merged 2026-12-18).** Before, a run read `definition.context` literally, so an authored agent on "Everything" got nothing from the connector: `get_credential` answered "not granted" and the first prompt listed no resources or credential names. Axioma's "Factory fix-and-PR" agent hit this: its only Google Cloud resource, `engens-prod`, holds the `gcp-bq-reader` credential, and the builder cannot store a single-resource connector as an explicit pick (ticking all of it collapses back to Everything). Now an authored agent that picks none of a granted connector's synced resources may read the credentials on any of them (`connectorsReachedWhole`, `connectors/shared/persistence/whole-reach.ts`); once it picks some, only the picked ones. The first prompt lists that connector's resources that carry a credential, without listing every repo or channel. System agents are unchanged: their definitions are Velo's code, and the Steward is granted whole platforms.

**Checkouts stay explicit.** Under Everything a run still checks out only the repository its trigger is about, not every repository the connector reaches, because cloning every repo on each run would be slow. A run checks out only the repositories ticked in the checklist, and with every one ticked it checks out none but the trigger's. The checklist's info tip says so.

Related: [trigger-follows-agent-reach](/engineering/api/trigger-follows-agent-reach.md) (the trigger's scope follows this reach), [connector-resource-ids-in-agent-definitions](/engineering/api/connector-resource-ids-in-agent-definitions.md) (which id a definition names a resource by).

## Timeline
- 2026-12-18: PR #279 merged: the last ticked resource of a connector is disabled and cannot be unticked (shahafa / Shahaf Shaked, [veloworkai/velo#279](https://github.com/veloworkai/velo/pull/279)).
- 2026-12-18: Run-time gap for the Everything reach described, with the Axioma agent as the case, and a fix (credentials for a whole-reached connector, a credential list in the first prompt, checkouts left explicit) proposed; PR open (shahafa, [veloworkai/velo#280](https://github.com/veloworkai/velo/pull/280)).
- 2026-12-18: PR #280 merged into main at 16:57 UTC: Everything now grants credentials to authored agents, the first prompt lists credentialed resources, checkouts stay explicit, and the checklist gains Select none (shahafa / Shahaf Shaked, [veloworkai/velo#280](https://github.com/veloworkai/velo/pull/280)).
- 2026-12-18: PR #284 merged into main (19:40 UTC): supersedes #279's disabled last box. No box is ever disabled; unticking the last one clears the list as Select none does; Select all shows whenever not every box is ticked (shahafa, [veloworkai/velo#284](https://github.com/veloworkai/velo/pull/284)).
