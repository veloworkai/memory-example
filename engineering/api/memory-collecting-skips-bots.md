---
type: System
title: Memory's collecting skips events written by bots by default
description: Memory's collecting (the events the Librarian gathers) skips events written by bots by default.
tags:
  - memory
  - librarian
  - events
  - settings
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/281
    title: veloworkai/velo#281
---
Memory's collecting (the events the Librarian gathers) skips events written by bots by default. In one busy org about a third of the events Memory collected in a week were comments from automated reviewers (Codex, Cursor, Claude, linear-code, github-actions), and they drove most of the collecting cost; they record what a tool flagged, not what the team decided. A switch in Settings > Memory > Collecting brings them back; it is off by default. The PR description calls it "Collect from bots"; the PR's last commit relabelled it "Collect from agents".

**Who counts as a bot.** Each event handler says which of its actor ids are bots (`EventHandlerBase.isBotActor`; GitHub counts any login ending in `[bot]`). The registry marks an event `botAuthored` only when **every** actor is a bot, so a bot's PR merged by a person still counts, and an event with no actors is not bot-authored.

**How it is skipped.** A binding with `excludeBots` skips a bot-authored event in the resolver's trigger pass. The Librarian puts `excludeBots` on every binding unless the org turns the setting on. The setting is read on each dispatch, like the collecting cadence, so changing it needs no convergence. Only Memory's collecting sets `excludeBots`; the agent builder never writes it, so other agents are unaffected.

**Storage.** A nullable column `memory_vaults.collect_from_bots`, where NULL means the default (off); migration `20261218163900_memory_collect_from_bots`. `memory_vaults` now holds five org-owned settings columns: `harvest_events`, `librarian_model`, `harvest_window_seconds`, `collect_from_bots`, `dream`.

Related: [incident-io-events](/engineering/api/incident-io-events.md) (what Memory harvests from incident.io), [trigger-event-filters](/engineering/api/trigger-event-filters.md) (other conditions on which events fire a trigger), [dreamer-curate-phase](/engineering/api/dreamer-curate-phase.md).

## Timeline
- 2026-12-18: PR #281 merged into main at 16:57 UTC: Memory's collecting skips bot-written events by default, with a setting to bring them back (shahafa / Shahaf Shaked, [veloworkai/velo#281](https://github.com/veloworkai/velo/pull/281)).
