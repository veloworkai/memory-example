---
type: Decision
title: Run now dispatches in the request, not through Temporal
description: "Merged in veloworkai/velo#245: the Agents page's Run now no longer goes through a Temporal workflow."
tags:
  - agents
  - api
  - decision
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/274
    title: veloworkai/velo#274
  - resource: https://github.com/veloworkai/velo/pull/245
    title: veloworkai/velo#245
---
Merged in veloworkai/velo#245: the Agents page's Run now no longer goes through a Temporal workflow. `POST /agents/:id/run` calls the orchestrator in the request and answers with the run's id, so the toast can offer View run, and each agent card's footer links to the run it describes. A dispatch that fails now returns an error to the request instead of being retried by Temporal. `dispatch` returns the run's id, or null when nothing was started, instead of a boolean. `AgentsModule` imports `AgentsOrchestrationModule` for this.

**Since #274 (2026-12-18), an authored agent started by hand takes `dispatchManual`, not `dispatchScheduled`**, under the `manual:<agentId>:<ms>:<uuid>` identity key: see [manual-agent-start](/engineering/api/manual-agent-start.md). The original path, `AgentOrchestratorService.dispatchScheduled` under the fire key `sched-<agentId>-manual-<ms>` (`manualFireKey`), is now used only by system agents (Settings › Memory's Dream now). Keep that key format stable for it, because the frontend and the demo seed recognise a manual press by it, so do not change `manualFireKey`. The "dispatch in the request, not through Temporal retries" decision itself still holds for both paths.

See [velo-agents-for-ticket-work](/decisions/velo-agents-for-ticket-work.md) for how agents are used.

## Timeline
- 2026-11-30: Recorded from the PR description (shahafa, veloworkai/velo#245, no URL given).
- 2026-11-30: PR merged into main, so the change is shipped rather than proposed. Spelled out that the `sched-<agentId>-manual-<ms>` key format must stay stable because the frontend and demo seed match on it (shahafa, [veloworkai/velo#245](https://github.com/veloworkai/velo/pull/245)).
- 2026-12-18: Partly superseded by #274: authored agents started by hand now use `dispatchManual` and a `manual:` key; the `dispatchScheduled` / `manualFireKey` path remains for system agents only (nturov-codo-tech, [veloworkai/velo#274](https://github.com/veloworkai/velo/pull/274), packages/api/CLAUDE.md and scheduling/CLAUDE.md in the PR).
