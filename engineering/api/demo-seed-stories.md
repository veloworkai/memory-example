---
id: demo-seed-stories
title: "Demo seed: one story per tenant (Acme and EY)"
tags: [demo-seed, architecture, config]
updated: 2026-12-05
sources:
  - https://github.com/veloworkai/velo/pull/255
---
Demo data (`packages/api/src/demo-seed`) is one "story" per demo tenant. A story is a `SeedStory` (`seed/story.ts`) registered in `SEED_STORIES` (`seed/stories.ts`). There are two: `acme` (`seed/acme.ts`, 9 agents, 189 runs locally) and `ey` (`seed/ey/`, 7 agents, 178 runs locally). `seedOrg` writes any story the same way, and Memory is written only when the story sets it. Shared `seed/schedule-runs.ts` builds the weekday-digest runs and schedule ticks that Acme's standup and dreamer scenarios once each copied. See [[demo-seed-standup-failure]] for the Acme standup scenario.

The EY story has 7 agents: audit (PBC evidence, SOX control testing, a daily engagement status), risk (a weekly regulatory scan, vendor risk reviews) and tax (VAT reconciliations, personal tax document intake). They run on Outlook, Jira, Confluence and a client's Priority ERP, with 90 days of runs. It has no Memory and no runnable agent.

Locally, `pnpm db:seed` resets both orgs, each in its own transaction: Acme `org_01KRTKFRSVK18R37C61N4CTNXG` and EY `org_01M90S6XVQXWPQBAQDZAG51TG1`. The old `SEED_ORG_ID` variable is gone. In production the reseed is driven by `DEMO_SEED_ORG_ID`, a comma-separated list of `story:org_id` pairs parsed by `parseDemoSeedOrgs`. Entries with an unknown story, a malformed id, a repeated org or a bare org id are ignored with a warning. Each org is reseeded in its own transaction, so one failing leaves the others reseeded, but the run still fails. The scheduler deletes the reseed Schedule at boot unless at least one entry parses. For the rollout steps see [[runbook-demo-seed-reseed]].

## Timeline
- 2026-12-05: Demo data reorganised into per-tenant stories, with a new EY story; `DEMO_SEED_ORG_ID` changed to `story:org_id` pairs; `SEED_ORG_ID` removed (shahafa, [veloworkai/velo#255](https://github.com/veloworkai/velo/pull/255), merged).
