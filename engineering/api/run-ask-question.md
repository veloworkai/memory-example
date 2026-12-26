---
type: System
title: "workflow.ask: an agent asks a person to choose (veloworkai/velo#301)"
description: workflow.ask is a tool on the run's workflow MCP surface, beside advance, wait, where and history.
tags:
  - runs
  - agents
  - workflow
  - mcp
  - migration
generated:
  by: process:velo-librarian
  at: 2026-12-21
sources:
  - resource: https://github.com/veloworkai/velo/pull/301
    title: veloworkai/velo#301
---
`workflow.ask` is a tool on the run's workflow MCP surface, beside `advance`, `wait`, `where` and `history`. It takes a `question` and 2 to 4 `options` (each a `label` and an optional `description`). The agent ends its response on it, and the person's pick arrives as a message to the run. The shape is `ChatOptionsPromptSchema` in `@velo/shared`, the same one a chat's `ask_options` takes (see [chat-ask-options-tool](/engineering/api/chat-ask-options-tool.md)).

Storage: the question is written to the wake's run row, in the new column `agent_instance_runs.ask` (jsonb, `{ question, options, askedAt }`). A newer ask replaces an earlier one. The run detail serves it as `logs[].ask`, and the Runs page draws it as buttons under the asking wake's last step. A pick is sent once, as the person's message, and only while the question is the thread's last word and the run is not at work.

Whether it also parks depends on the wake:
- **A wake a person wrote to** (a message wake, or one that took a message live; see [run-messages](/engineering/web/run-messages.md)) only records the question. That wake's outcome is already stamped, and parking would overwrite the stamp and keep a finished run open. The pick arrives as the person's next message.
- **Any other wake** also parks, as `wait` does, with the question as `waitingFor`. A message wakes a park. A test run has nobody to answer, so it parks there, which is its answer.
- A workflow with no steps refuses the ask and writes nothing, as `wait` does.

Deploy gotcha: the migration `run_ask` (`packages/api/drizzle/20261221084808_run_ask`, `ALTER TABLE agent_instance_runs ADD COLUMN ask jsonb`) must be applied on deploy. PR #301's test plan left "Apply the `run_ask` migration on deploy" unchecked when it merged. See [runbook-deploy](/ops/runbook-deploy.md).

Code: `packages/api/src/agents-orchestration/navigation/` (`navigation.service.ts`, `workflow-mcp.service.ts`; docs in its `CLAUDE.md`). The prompts now tell the agent about `workflow.ask`: the edge block says to call it when a person must choose first, and the message prompt says to call it to let them choose.

## Timeline
- 2026-12-21: PR #301 merged into main, adding `workflow.ask`, the `agent_instance_runs.ask` column and the `run_ask` migration (nturov-codo-tech, [veloworkai/velo#301](https://github.com/veloworkai/velo/pull/301)).
