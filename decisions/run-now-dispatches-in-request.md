---
id: run-now-dispatches-in-request
title: "Run now dispatches in the request, not through Temporal"
tags: [agents, api, decision]
updated: 2026-11-30
sources:
  - https://github.com/veloworkai/velo/pull/245
---
Merged in veloworkai/velo#245: the Agents page's Run now no longer goes through a Temporal workflow. `POST /agents/:id/run` calls `AgentOrchestratorService.dispatchScheduled` (the same path a Schedule fire takes) in the request and answers `{ runId }`, so the toast can offer View run, and each agent card's footer links to the run it describes. A dispatch that fails now returns an error to the request instead of being retried by Temporal. The fire key keeps its `sched-<agentId>-manual-<ms>` format (`manualFireKey`), because the frontend and the demo seed recognise a manual press by it, so do not change that format. `dispatch` returns the run's id, or null when nothing was started, instead of a boolean. `AgentsModule` imports `AgentsOrchestrationModule` for this.

See [[velo-agents-for-ticket-work]] for how agents are used.

## Timeline
- 2026-11-30: Recorded from the PR description (shahafa, veloworkai/velo#245, no URL given).
- 2026-11-30: PR merged into main, so the change is shipped rather than proposed. Spelled out that the `sched-<agentId>-manual-<ms>` key format must stay stable because the frontend and demo seed match on it (shahafa, [veloworkai/velo#245](https://github.com/veloworkai/velo/pull/245)).
