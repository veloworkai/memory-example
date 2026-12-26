---
type: System
title: "Agent evals: testing a draft before it is deployed"
description: In the builder's Test panel you try the draft on a recent real event, keep a run as a test case, and run the cases on saved or live reads against both the draft and the deployed version.
tags:
  - evals
  - architecture
  - agents
generated:
  by: process:velo-librarian
  at: 2026-12-13
sources:
  - resource: https://github.com/veloworkai/velo/pull/261
    title: veloworkai/velo#261
---
Shipped in PR #261 (merged into main 2026-12-13), an agent can be tested before it is deployed. In the builder's Test panel you try the draft on a recent real event, keep a run as a test case, and run the cases on saved or live reads against both the draft and the deployed version.

A test run is a real run, not a simulation: an `EVAL` instance (`agent_instances.kind = 'EVAL'`) with the draft frozen in `definition_override`, on the same workflow, prompts and container as a production run. It also carries the draft's role and description (`eval_runs.identity` -> `agent_instances.identity_override`), so a draft is tested as itself and not as the deployed agent. Connector writes are recorded and not sent: see [eval-sandbox](/engineering/evals/eval-sandbox.md).

Grading: checks are graded in code, and criteria by an LLM judge on the org's own model credentials. `evalBatchWorkflow` settles, grades and archives each run, advanced by `advanceEvalBatch`, which retries without limit. If a batch's workflow can't start, its rows are deleted and the request fails, so no batch is left queued. `temporal-resync` restarts unfinished batches on a fresh Temporal cluster. A new agent's cases live on a hidden `DRAFT` agent row that Deploy promotes, keeping its cases. Recent events are kept as samples only with an admin's consent: [admin-consent-for-kept-test-events](/decisions/admin-consent-for-kept-test-events.md). A redelivered webhook is kept as one sample (`eval_samples.dedup_key`, unique per org). Test runs are kept out of reports and limits: [eval-runs-excluded-from-reports](/engineering/evals/eval-runs-excluded-from-reports.md).

The Platform API can run a deployed agent's tests and read the results: `run_agent_tests`, `get_test_batch` and `list_agent_tests` (`packages/api/src/platform-api/operations/evals.operations.ts`). In the builder, the Test toggle is disabled, with a tooltip, for connector-mode drafts while no events are kept. Code and docs: `packages/api/src/evals/` and `packages/api/src/evals/CLAUDE.md` in veloworkai/velo; the panel is under `packages/frontend/app/agents/components/builder/test/`, and its design is in `packages/frontend/app/agents/CLAUDE.md § The Test panel`.

## Timeline
- 2026-12-05: Evals proposed and, after review fixes, pushed: batch start can no longer orphan a batch, the draft's identity is used for a test, and a redelivered webhook is kept as one sample (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
- 2026-12-06: Recorded the Platform API test operations and the connector-mode Test toggle rule from the PR description; the PR was still open (Shahaf Shaked, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261)).
- 2026-12-13: PR #261 merged into main, so the Evals feature (Test panel, `/evals` routes, Platform API test operations, demo seed data for Acme) has shipped (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261)).
