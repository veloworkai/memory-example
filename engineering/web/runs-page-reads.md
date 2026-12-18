---
id: runs-page-reads
title: "Runs page: how often it reads (polling, retries, grouped sections)"
tags: [runs, frontend, rate-limit, gotcha]
updated: 2026-12-18
sources:
  - https://github.com/veloworkai/velo/commit/a2ff87d4c78bc2be8993749f65f42486422370fd
  - https://github.com/veloworkai/velo/pull/283#issuecomment-7847963735
  - https://github.com/veloworkai/velo/pull/283
---
Since veloworkai/velo#283 the Runs page reads less. The list and an open run poll every 5 seconds (was 2). A 4xx read is never retried, so a 429 is not spent again; 5xx and network failures are retried up to three times (`queryRetry.ts`).

**Group by agent.** Every section starts shut. A section reads its agent's runs only while it is open and near the screen, and polls every 5 seconds only while one of its runs is at work, since that run's end changes neither. Polling every section would pass the API's per-caller limit (60 requests in 10 seconds, as the frontend docs state it) once a few dozen are in view, see [[rate-limiting]]. Which sections are open is kept per browser (`runs-expanded` in `localStorage`), not in the link. Velo's own agents get a section only when the Agent filter picks them. There is no Expand all, since opening every section would read them all.

**Paging.** Load more by 5 replaces the numbered pager, in the list and in each agent section. A `?page=` link starts at the newest run.

Related: [[run-messages]], [[run-chat-files]].

## Timeline
- 2026-12-18: PR #283 merged with the lower polling, the no-retry-on-4xx rule, collapsed grouped sections and Load more by 5; its last push dropped Expand all (Nikita Turov / nturov-codo-tech, [veloworkai/velo#283](https://github.com/veloworkai/velo/pull/283), [commit a2ff87d](https://github.com/veloworkai/velo/commit/a2ff87d4c78bc2be8993749f65f42486422370fd)).
