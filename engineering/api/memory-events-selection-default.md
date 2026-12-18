---
id: memory-events-selection-default
title: "Memory's events setting: no selection follows every useful event"
tags: [memory, librarian, events, settings]
updated: 2026-12-18
sources:
  - https://github.com/veloworkai/velo/pull/285
---
In Settings > Memory > Events an org picks which events Memory collects. The default is no stored selection (`null`), and that means the org follows every useful event, including events of a connector connected later. Any other save stores the explicit list of picked events as it is. The **Use every useful event** button saves the default (`null`) at once, which puts the org back on following everything. Because it saves straight away, it undoes any unticking, so it is no starting point for unticking a few events.

Related: [[memory-collecting-skips-bots]] (the other Collecting setting, bot-written events).

## Timeline
- 2026-12-18: The default and the button's behaviour described in the description of PR #285, which proposes replacing the button with Select all (ticks everything, saves nothing; saving everything ticked and none narrowed to channels or repos stores `null`); the PR was open at the time of writing, so the button may since have changed (shahafa / Shahaf Shaked, [veloworkai/velo#285](https://github.com/veloworkai/velo/pull/285)).
