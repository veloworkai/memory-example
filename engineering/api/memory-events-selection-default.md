---
type: System
title: "Memory's events setting: no selection follows every useful event"
description: In Settings > Memory > Events an org picks which events Memory collects.
tags:
  - memory
  - librarian
  - events
  - settings
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/285
    title: veloworkai/velo#285
---
In Settings > Memory > Events an org picks which events Memory collects. The default is no stored selection (`null`), and that means the org follows every useful event, including events of a connector connected later. Any other save stores the explicit list of picked events as it is, and that list does not pick up a connector connected later.

**Select all.** The picker has a **Select all** button (it replaced "Use every useful event", PR #285, merged 2026-12-18). It ticks every event and saves nothing, so a person can untick the few they do not want and then press **Save selection**. It is hidden while every event is already ticked. The reason: people cutting collecting cost want to start from everything and untick a few, and the old button saved straight away, which undid any unticking.

**Saving everything ticked stores `null`.** Saving with every event ticked and none narrowed to particular channels or repos stores `null`, the default, not a list. The org then follows every useful event again, as the old button did. Any other save stores the list as before.

Related: [memory-collecting-skips-bots](/engineering/api/memory-collecting-skips-bots.md) (the other Collecting setting, bot-written events).

## Timeline
- 2026-12-18: The default and the button's behaviour described in the description of PR #285, which proposes replacing the button with Select all (ticks everything, saves nothing; saving everything ticked and none narrowed to channels or repos stores `null`); the PR was open at the time of writing, so the button may since have changed (shahafa / Shahaf Shaked, [veloworkai/velo#285](https://github.com/veloworkai/velo/pull/285)).
- 2026-12-18: PR #285 merged into main: "Use every useful event" is replaced by Select all, which ticks everything and saves nothing; saving all ticked and none narrowed stores `null`; the Memory module doc's line on clearing a selection was updated (shahafa, [veloworkai/velo#285](https://github.com/veloworkai/velo/pull/285)).
