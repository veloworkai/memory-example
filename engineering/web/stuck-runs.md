---
id: stuck-runs
title: "Stuck runs"
tags: [runs, frontend, filters]
updated: 2026-11-29
sources:
  - https://github.com/veloworkai/velo/pull/243
---
Proposed in veloworkai/velo#243 (open, not yet merged when recorded): "stuck" is a state of its own, defined once in `@velo/shared` as `isStuckRun`. A run is stuck when it is idle and either parked waiting for an answer, or idle past the org's threshold. The Runs list, its Status filter, the Overview badge and the Steward's report all read that one rule. The run instance carries `waiting_for` and `last_active_at` so a list can filter and sort on stuck.

Gotcha: stuck and a status are exclusive in the Runs filter. Every filter rule is ANDed, so asking for both listed nothing at all.

`TableFilter` gains a one-level `or` group, which lets a list ask the server for stuck runs. The group is one level deep only.

## Timeline
- 2026-11-29: Stuck defined once as `isStuckRun`; filter exclusivity and the one-level `or` group in `TableFilter` described (tomer-codo, [veloworkai/velo#243](https://github.com/veloworkai/velo/pull/243)). Based on the PR description only.
