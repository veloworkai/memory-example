---
id: stuck-runs
title: "Stuck runs (proposed, not adopted)"
tags: [runs, frontend, filters]
updated: 2026-11-30
sources:
  - https://github.com/veloworkai/velo/pull/247
  - https://github.com/veloworkai/velo/pull/243
---
A "stuck" run status was proposed in veloworkai/velo#243, which was closed without merging. #247 deliberately left out the "stuck" run status and its backend, so as of #247 it is not part of the app. See [[take-tomer-design-pass-selectively]].

The proposal, as written in #243 (the details come from the PR description only):
- Stuck was defined once in `@velo/shared` as `isStuckRun`: a run that is idle and either parked waiting for an answer or idle past the org's threshold. The Runs list, its Status filter, the Overview badge and the Steward's report would all have read that one rule. The run instance would have carried `waiting_for` and `last_active_at`.
- Gotcha it identified: stuck and a status would be exclusive in the Runs filter, because every filter rule is ANDed and asking for both lists nothing.
- `TableFilter` would gain a one-level `or` group, which lets a list ask the server for stuck runs. The group is one level deep only.

## Timeline
- 2026-11-29: Stuck defined once as `isStuckRun`; filter exclusivity and the one-level `or` group in `TableFilter` described (tomer-codo, [veloworkai/velo#243](https://github.com/veloworkai/velo/pull/243)). Based on the PR description only.
- 2026-11-30: #243 was closed unmerged. #247 left out the "stuck" run status and its backend on purpose (shahafa, [veloworkai/velo#247](https://github.com/veloworkai/velo/pull/247)).
