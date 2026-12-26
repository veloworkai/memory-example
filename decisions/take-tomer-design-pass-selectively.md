---
type: Decision
title: "Take Tomer's design pass selectively (#247 replaces #243)"
description: Tomer's whole design-system branch (veloworkai/velo#243, by tomer-codo) was closed without merging.
tags:
  - decision
  - frontend
  - design
generated:
  by: process:velo-librarian
  at: 2026-11-30
sources:
  - resource: https://github.com/veloworkai/velo/pull/247
    title: veloworkai/velo#247
  - resource: https://github.com/veloworkai/velo/pull/243
    title: veloworkai/velo#243
---
Tomer's whole design-system branch (veloworkai/velo#243, by tomer-codo) was closed without merging. Its pieces were taken page by page in #247 (shahafa), adapted to what main had since changed (run phases, the run graph, Run now opening its run). It covered Overview, Agents, Runs, Memory, Connectors and Settings.

Left out on purpose:
- the "stuck" run status and its backend ([stuck-runs](/engineering/web/stuck-runs.md));
- the "Run Monitor" rename ([run-monitor](/engineering/web/run-monitor.md));
- the sad bot;
- the "All …" rows in every filter (only the Memory collecting-scope dropdown has an opt-in "Any …" row);
- the date picker restyle.

The PR gives no reasons beyond "adapted to what main has since changed". Not yet checked in a browser at merge: Overview's charts, and Memory's pages (see [infisical-secrets-cache](/engineering/api/infisical-secrets-cache.md)).

## Timeline
- 2026-11-30: #243 closed unmerged at 19:38 UTC. #247 was opened at 19:50 UTC and merged at 19:54 UTC with the selections and omissions above (shahafa, [veloworkai/velo#247](https://github.com/veloworkai/velo/pull/247); superseded [veloworkai/velo#243](https://github.com/veloworkai/velo/pull/243), tomer-codo).
