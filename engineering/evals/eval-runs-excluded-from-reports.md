---
id: eval-runs-excluded-from-reports
title: "Test runs are not the org's work: kept out of reports and limits"
tags: [evals, convention, billing]
updated: 2026-12-05
sources:
  - https://github.com/veloworkai/velo/pull/261
---
Per PR #261 (open as of 2026-12-05), a test run ([[agent-evals-overview]]) never counts against the plan's monthly run count or an agent's spend limit ([[agent-spend-limit]]). `productionInstanceSql` keeps `EVAL` instances out of Overview, Runs, agent stats, the Steward, the resolver and proof publishing. Any new report or query over `agent_instances` should use it, or test runs will show up as the org's work.

## Timeline
- 2026-12-05: Test runs exempted from run and spend limits and filtered out of production reads (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
