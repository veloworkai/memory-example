---
type: System
title: "Runs page: how often it reads (polling, retries, grouped sections)"
description: Since veloworkai/velo#283 the Runs page reads less.
tags:
  - runs
  - frontend
  - rate-limit
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/288
    title: veloworkai/velo#288
  - resource: https://github.com/veloworkai/velo/commit/a2ff87d4c78bc2be8993749f65f42486422370fd
  - resource: https://github.com/veloworkai/velo/pull/283#issuecomment-7847963735
    title: veloworkai/velo#283
  - resource: https://github.com/veloworkai/velo/pull/283
    title: veloworkai/velo#283
---
Since veloworkai/velo#283 the Runs page reads less. The list and an open run poll every 5 seconds (was 2). A 4xx read is never retried, so a 429 is not spent again; 5xx and network failures are retried up to three times (`queryRetry.ts`).

**Group by agent.** Every section starts shut. A section reads its agent's runs only while it is open and near the screen, and polls every 5 seconds only while one of its runs is at work, since that run's end changes neither. Polling every section would pass the API's per-caller limit (60 requests in 10 seconds, as the frontend docs state it) once a few dozen are in view, see [rate-limiting](/engineering/api/rate-limiting.md). Which sections are open is kept per browser (`runs-expanded` in `localStorage`), not in the link. Velo's own agents get a section only when the Agent filter picks them. **Expand all is back (PR #288, merged 2026-12-18)** at the product owner's request: once every section is shut, the Collapse all button reads Expand all and opens them, each still reading only once it is near the screen, so it loads only the sections in view. It had been removed in a2ff87d4 because opening every section would read them all. A section no longer shows an "N of M" count; the ungrouped list keeps its count.

**Paging.** Load more by 5 replaces the numbered pager, in the list and in each agent section. A `?page=` link starts at the newest run.

Related: [run-messages](/engineering/web/run-messages.md), [run-chat-files](/engineering/api/run-chat-files.md).

## Timeline
- 2026-12-18: PR #283 merged with the lower polling, the no-retry-on-4xx rule, collapsed grouped sections and Load more by 5; its last push dropped Expand all (Nikita Turov / nturov-codo-tech, [veloworkai/velo#283](https://github.com/veloworkai/velo/pull/283), [commit a2ff87d](https://github.com/veloworkai/velo/commit/a2ff87d4c78bc2be8993749f65f42486422370fd)).
- 2026-12-18: PR #288 (open, unmerged) restores Expand all at the product owner's request; the author notes sections still load only when open and near the screen (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
- 2026-12-18: PR #288 merged into main (19:41 UTC): Expand all is live; grouped sections drop the "N of M" count, the ungrouped list keeps it (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
