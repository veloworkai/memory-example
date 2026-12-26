# Notes

* [Agent evals: testing a draft before it is deployed](/engineering/evals/agent-evals-overview.md) - In the builder's Test panel you try the draft on a recent real event, keep a run as a test case, and run the cases on saved or live reads against both the draft and the deployed version.
* [A new agent's tests live on a hidden DRAFT agent row](/engineering/evals/eval-draft-agent-row.md) - Per PR #261 (merged 2026-12-13), test cases belong to an agent (agent-evals-overview).
* [Test runs are not the org's work: kept out of reports and limits](/engineering/evals/eval-runs-excluded-from-reports.md) - Per PR #261 (merged 2026-12-13), a test run (agent-evals-overview) never counts against the plan's monthly run count (runs_per_month, here or in prepareTurn) or an agent's spend limit (agent-spend-limit). productionInstanceSql() /…
* [Eval sandbox: what a test run records, replays and refuses](/engineering/evals/eval-sandbox.md) - Per PR #261 (merged 2026-12-13), test runs (agent-evals-overview) call tools through the MCP sandbox EVAL_SANDBOX.
