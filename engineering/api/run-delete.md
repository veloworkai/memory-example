---
type: System
title: "Deleting a run (DELETE /runs/tasks/:id): hidden, not erased"
description: Every run's ⋯ menu offers Delete run after a confirm, archived runs included.
tags:
  - runs
  - archive
  - api
  - database
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-20
sources:
  - resource: https://github.com/veloworkai/velo/pull/299
    title: veloworkai/velo#299
---
Shipped in veloworkai/velo#299 (merged 2026-12-20). Every run's ⋯ menu offers **Delete run** after a confirm, archived runs included. A run that isn't archived shows Archive run and Delete run; an archived run shows Delete run alone. After a delete the run closes, leaves the list, and a "Run deleted" toast shows.

**How it works.** `DELETE /runs/tasks/:id` (permission `agents:run`) and the platform API's `delete_run` (`DELETE /v1/runs/{runId}`) both go through `RunDeleteService`:
1. It archives the run through `RunArchiveService` (stopping a live one, reclaiming its compute and disk; see [run-archive-state](/engineering/api/run-archive-state.md)).
2. It stamps `agent_instances.deleted_at` (a new nullable column, migration `20261220163747_agent_instance_deleted_at`) and sets `identityKey` to `deleted:<id>`.

Deleting an already-deleted run does nothing; another org's run and a test run 404. Because it needs only `agents:run`, an Operator can delete the runs of agents they reach ([roles-and-permissions](/engineering/api/roles-and-permissions.md)).

**Hidden, not erased.** The `runs`, `memoryRuns` and `agentInstanceRuns` data tables, `requireRun` (so every `/runs/tasks/:id` route 404s, for admins and API keys too) and the Steward's `get_run` leave a deleted run out, through `SHOWN_INSTANCE_WHERE` / `SHOWN_INSTANCE_FILTER` (`shared/modules/db/live-instance.ts`). Its rows stay, so the plan's run count, the agent's spend limit ([agent-spend-limit](/engineering/billing/agent-spend-limit.md)) and the Overview still count it: deleting runs cannot be used to get under a limit. The audit log (`agentAuditLogs`) keeps its tool calls. Convention: apply `SHOWN_INSTANCE_WHERE` where a run is *shown*, never where one is *counted*. A deleted run is always archived, so a read already narrowed to `LIVE_INSTANCE_WHERE` needs it too only when it names a run by id. This is the one exception to [keep-archived-runs-listed](/decisions/keep-archived-runs-listed.md).

**Gotchas.**
- The freed `identityKey` means the next event on the same ticket or PR starts a *new* run instead of recovering the deleted one.
- The stamp is conditional on the row still being archived and not recovered. A trigger that recovers the run mid-delete gets a 409 and nothing is hidden.
- Delete removes nothing the run made: its pull request, ticket or channel is left as it is.
- It cannot be undone.
- Locally, run `pnpm db:migrate` after pulling for the new column; see [runbook-drizzle-migration-deploy](/ops/runbook-drizzle-migration-deploy.md).

**UI.** Archive run uses the archive icon and Delete the trash icon, and the menu now comes before the graph toggle in the run header. In the same PR, destructive confirm dialogs across the app got a solid red confirm button on `shadow-xs`, level with Cancel, instead of a soft tint that looked sunken (documented in packages/frontend/CLAUDE.md). The PR said it was not yet clicked through end to end in a running app.

Compare [run-stop](/engineering/api/run-stop.md) (stop without archiving).

## Timeline
- 2026-12-20: Delete run shipped: `RunDeleteService`, `DELETE /runs/tasks/:id`, platform API `delete_run`, the `agent_instances.deleted_at` column, and the solid red destructive confirm button (shahafa, [veloworkai/velo#299](https://github.com/veloworkai/velo/pull/299), merged 2026-12-20).
