---
type: System
title: Files attached to a run message (agent_event_files, workflow.download_file)
description: "A person can add files to a run's message box by paperclip, drop or paste: up to 5 files, 10 MB each and 15 MB per message."
tags:
  - runs
  - agents
  - files
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/commit/43e3524405235914cf758c9a3b19c62e5f3711ee
  - resource: https://github.com/veloworkai/velo/pull/283#issuecomment-7848028073
    title: veloworkai/velo#283
  - resource: https://github.com/veloworkai/velo/pull/283
    title: veloworkai/velo#283
---
A person can add files to a run's message box by paperclip, drop or paste: up to 5 files, 10 MB each and 15 MB per message. They show as chips on the message. A message may carry files with no text, but one with neither text nor files is refused by the schema (`SendRunMessageSchema`). Per the PR's generated walkthrough, a manual start can carry files too.

**Storage.** Files are rows of `agent_event_files` (bytea `content`), written in the same transaction as the event and removed with it: the foreign key cascades from `agent_events` (migration `20261218161451_agent_event_files`, with an org index). Only name, size and id stay in the event payload, which draws the chips in the thread.

**How the agent gets one.** The agent's prompt lists each file (name, type, size, id). The agent calls `workflow.download_file`, which returns a single-use download into `/workspace/in/<fileId>/` and refuses a file that is not linked to the caller's own run. Mail attachments go through the same download route, which is why the download needed its own throttle bucket, see [rate-limiting](/engineering/api/rate-limiting.md). The request log redacts everything after `files/` on an `/agent-runs/:runId/files/` path, in the URL and in the route params, whatever the token's shape.

**Gotcha: nothing prunes the files (as of 2026-12-18).** Event retention never removes events, and deleting an agent leaves its events and their files behind, so the table only grows, by up to 15 MB per message. The PR says this matches the "delete nothing of the customer's" policy. A follow-up is planned and had not landed: the bytes are deleted once the agent downloads a file, and a file never downloaded is deleted when its run ends. Check whether it merged before relying on either behaviour.

Related: [manual-agent-start](/engineering/api/manual-agent-start.md) (starting a run by hand, with an optional name), [run-messages](/engineering/web/run-messages.md) (messaging a run), [runs-page-reads](/engineering/web/runs-page-reads.md).

## Timeline
- 2026-12-18: PR #283 merged: files in run chat, stored in `agent_event_files`, fetched with `workflow.download_file`; the request log's run-file token redaction widened in its last push to any token shape (Nikita Turov / nturov-codo-tech, [veloworkai/velo#283](https://github.com/veloworkai/velo/pull/283), [commit 43e3524](https://github.com/veloworkai/velo/commit/43e3524405235914cf758c9a3b19c62e5f3711ee)).
- 2026-12-18: Retention agreed as a follow-up, not yet landed: delete the bytes once the agent downloads a file, and an undownloaded file when its run ends (Nikita Turov, in the PR conversation as recorded by the review bot, [veloworkai/velo#283](https://github.com/veloworkai/velo/pull/283#issuecomment-7848028073)).
