---
type: System
title: "Agent access: who reaches an agent (agent_access)"
description: "Merged in veloworkai/velo#274 (2026-12-18). agent_access rows say who reaches an agent: everyone, or the people listed."
tags:
  - agents
  - access
  - api
  - permissions
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/294
    title: veloworkai/velo#294
  - resource: https://github.com/veloworkai/velo/pull/275
    title: veloworkai/velo#275
  - resource: https://github.com/veloworkai/velo/pull/274#issuecomment-7843128279
    title: veloworkai/velo#274
  - resource: https://github.com/veloworkai/velo/pull/274#issuecomment-7843003089
    title: veloworkai/velo#274
  - resource: https://github.com/veloworkai/velo/pull/274#issuecomment-7842956676
    title: veloworkai/velo#274
  - resource: https://github.com/veloworkai/velo/pull/274
    title: veloworkai/velo#274
---
Merged in veloworkai/velo#274 (2026-12-18). `agent_access` rows say who reaches an agent: everyone, or the people listed. The creator and admins always reach it, and so do system agents (they are Velo features, not something a person built). Whoever reaches an agent may use it and change it, **including its access**. Everyone else no longer sees the agent, its runs, its audit log or its tests, in the app or the platform API; they get a 404. The builder's pane has an Access row, which since #294 is a checkbox list of the org's members (it was Everyone / Specific people tabs). All members are ticked by default, with Select none and Select all in the heading. Ticking every member stores *everyone*, so people who join later reach the agent too. The owner is listed first, ticked and fixed. A picked person who has left the org shows as "Former member" until unticked, and a search box appears from 6 members. What a person may do with an agent they reach is decided separately by their role's permissions ([roles-and-permissions](/engineering/api/roles-and-permissions.md)); since #275 "may change it" also needs `agents:manage`.

Where it lives (API): `agents/access/agent-access.service.ts` decides reach in one query; `visible-agents.ts` (`ofUsableAgents`) is the same rule as SQL for table scopes; `RunAccessGuard` (`run-access.guard.ts`) returns 404 on `/runs/tasks/:id/*` for runs of agents the person does not reach.

**Org-member check.** `PUT /agents/:id/access` and `POST /agents` check each *newly named* person against the org's active WorkOS members and answer 400 for anyone else. A person the agent already names may stay, so someone who left the org does not block saving the rest. The creator is never checked. This was a known gap in the first version of the PR and was fixed before merge (f37db3d2). Gotcha (from the review bot, so lower confidence): the check is skipped when WorkOS returns an empty member list (for example no WorkOS key), so such an environment can name non-members.

**Rollout.** Migration `20261218103211_agent_access` creates the table and gives every existing authored agent an "everyone" row, so nobody lost access when it shipped. The insert is idempotent (`ON CONFLICT DO NOTHING`). The review bot read only 30 of 152 files line by line and no human review was recorded on the PR.

Related: [manual-agent-start](/engineering/api/manual-agent-start.md), [trigger-follows-agent-reach](/engineering/api/trigger-follows-agent-reach.md) (that note is about a trigger's resource reach, a different thing from who may reach the agent), [runbook-drizzle-migration-deploy](/ops/runbook-drizzle-migration-deploy.md), [roles-and-permissions](/engineering/api/roles-and-permissions.md).

## Timeline
- 2026-12-18: Agent access shipped: `agent_access` model, 404s for people who do not reach an agent, Access row in the builder, and the migration that gave existing authored agents an everyone row (nturov-codo-tech, [veloworkai/velo#274](https://github.com/veloworkai/velo/pull/274), merged 2026-12-18).
- 2026-12-18: Added the org-membership check on `PUT /agents/:id/access` and `POST /agents` (400 for non-members), replacing the "known gap" listed in the first description; existing names may stay, the creator is never checked (nturov-codo-tech, [PR comment](https://github.com/veloworkai/velo/pull/274#issuecomment-7843128279)).
- 2026-12-18: Review bot noted the member check is skipped when WorkOS returns an empty member list, and that 122 of 152 files were not read line by line before merge (velo-github-connector bot, [review comment](https://github.com/veloworkai/velo/pull/274#issuecomment-7843003089)).
- 2026-12-18: Role permissions layered on top of reach: reach still decides which agents a person sees; Operator/Builder/Admin decide what they may do (nturov-codo-tech, [veloworkai/velo#275](https://github.com/veloworkai/velo/pull/275), merged 2026-12-18).
- 2026-12-19: The builder's Access row changed from Everyone / Specific people tabs to a member checkbox list: all ticked by default, ticking everyone stores *everyone*, owner fixed first, "Former member" for departed picks, search from 6 members (shahafa, [veloworkai/velo#294](https://github.com/veloworkai/velo/pull/294), merged 2026-12-19).
