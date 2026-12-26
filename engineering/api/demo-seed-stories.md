---
type: System
title: "Demo seed: one story per tenant (Acme and EY)"
description: Demo data (packages/api/src/demo-seed) is one "story" per demo tenant.
tags:
  - demo-seed
  - architecture
  - config
generated:
  by: process:velo-librarian
  at: 2026-12-13
sources:
  - resource: https://github.com/veloworkai/velo/pull/264
    title: veloworkai/velo#264
  - resource: https://github.com/veloworkai/velo/pull/255
    title: veloworkai/velo#255
---
Demo data (`packages/api/src/demo-seed`) is one "story" per demo tenant. A story is a `SeedStory` (`seed/story.ts`) registered in `SEED_STORIES` (`seed/stories.ts`). There are two: `acme` (`seed/acme.ts`, 9 agents, 189 runs locally) and `ey` (`seed/ey/`). `seedOrg` writes any story the same way, and Memory is written only when the story sets it. Shared `seed/schedule-runs.ts` builds the weekday-digest runs and schedule ticks that Acme's standup and dreamer scenarios once each copied. See [demo-seed-standup-failure](/engineering/api/demo-seed-standup-failure.md) for the Acme standup scenario.

The EY story is a finance audit from the audited company's side: Acme Ltd, an Israeli company whose books are in SUMIT and Priority, audited by EY. On `main` it has four agents and sixteen runs over 90 days: Annual Audit (reconciles the two systems every month and reports), Audit Review (treats that report as a claim, checks both systems itself, and can contradict it), Evidence Request (answers EY's request lists with each document, its system and its number) and Tax Prep (prepares the monthly VAT pack and asks a person for what the books cannot answer, never files; see [ey-tax-prep-request-assistance-loop](/engineering/api/ey-tax-prep-request-assistance-loop.md)). One Outlook mailbox serves them, each agent at its own address, and Google Drive holds the workpapers. It has no Memory and no runnable agent. Two of the sixteen runs are manual (`seed-org.test.ts`).

Locally, `pnpm db:seed` resets both orgs, each in its own transaction: Acme `org_01KRTKFRSVK18R37C61N4CTNXG` and EY `org_01M90S6XVQXWPQBAQDZAG51TG1`. The old `SEED_ORG_ID` variable is gone. In production the reseed is driven by `DEMO_SEED_ORG_ID`, a comma-separated list of `story:org_id` pairs parsed by `parseDemoSeedOrgs`. Entries with an unknown story, a malformed id, a repeated org or a bare org id are ignored with a warning. Each org is reseeded in its own transaction, so one failing leaves the others reseeded, but the run still fails. The scheduler deletes the reseed Schedule at boot unless at least one entry parses. For the rollout steps see [runbook-demo-seed-reseed](/ops/runbook-demo-seed-reseed.md).

## Timeline
- 2026-12-05: Demo data reorganised into per-tenant stories, with a new EY story; `DEMO_SEED_ORG_ID` changed to `story:org_id` pairs; `SEED_ORG_ID` removed (shahafa, [veloworkai/velo#255](https://github.com/veloworkai/velo/pull/255), merged).
- 2026-12-08: Corrected the EY description. An earlier version of this note said 7 agents (audit, risk and tax across Jira and Confluence) and 178 runs locally. The story's own docs in the code (`seed/ey/index.ts`, shown in #264) describe three finance-audit agents and twelve runs, with no Memory, so those figures are superseded. Also recorded that #264 proposes a fourth agent, Tax Prep, taking it to sixteen runs and two manual ones (tomer-codo, [veloworkai/velo#264](https://github.com/veloworkai/velo/pull/264), open).
- 2026-12-13: PR #264 merged into `main`: the EY story now has four agents (Tax Prep added), sixteen runs, two of them manual (shahafa, [veloworkai/velo#264](https://github.com/veloworkai/velo/pull/264)).
