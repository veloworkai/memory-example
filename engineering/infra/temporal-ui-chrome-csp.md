---
type: System
title: Temporal UI blank in Chrome 158+ (fixed by 2.58.1)
description: The Temporal operator UI (http://temporal.velo.internal:8080) rendered a blank page in Chrome 158+ on temporalio/ui 2.55.0.
tags:
  - infra
  - temporal
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-05
sources:
  - resource: https://github.com/veloworkai/velo/pull/256
    title: veloworkai/velo#256
---
The Temporal operator UI (http://temporal.velo.internal:8080) rendered a blank page in Chrome 158+ on `temporalio/ui` 2.55.0. The UI ships its own CSP meta tag, `script-src 'strict-dynamic'` plus the hash of its inline SvelteKit bootstrap. The bootstrap's `import()` of the app inherits "parser-inserted", which `'strict-dynamic'` admits only with a nonce. It used to slip through via `modulepreload`, a CSP bypass Chromium closed in 158. Our server sent what 2.55.0 intends, so the page was broken, not our config. The upstream issue is temporalio/ui#4125 and the fix is temporalio/ui#4126 (`'self'` instead of `'strict-dynamic'`). 2.58.1 is the first release with it. The image tag is set in `infra/modules/temporal/variables.tf`.

Applying a UI bump (`tofu apply`) takes the Temporal server down for a minute or two. The UI is a sidecar in the Temporal server's ECS task, and the service is stop-then-start (`deployment_minimum_healthy_percent = 0`). Workflows are durable, but the API and worker can't reach Temporal until the new task is up. The bump does not touch `TEMPORAL_CSRF_COOKIE_INSECURE` (writes over plain HTTP, commit 3ce1c8d4). The PR was merged to main on 2026-12-05. Whether `tofu apply` has been run is not recorded.

## Timeline
- 2026-12-05: `temporalio/ui` bumped from 2.55.0 to 2.58.1 to fix the blank UI in Chrome 158+ (shahafa, [veloworkai/velo#256](https://github.com/veloworkai/velo/pull/256), merged).
