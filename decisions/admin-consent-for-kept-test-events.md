---
type: Decision
title: Only an admin can agree to keeping recent events for tests
description: "Per PR #261 (merged 2026-12-13), recent real events are kept as test samples (agent-evals-overview) only after an org admin agrees in Settings › Tests (tests.collectEvents)."
tags:
  - evals
  - decision
  - privacy
  - settings
generated:
  by: process:velo-librarian
  at: 2026-12-13
sources:
  - resource: https://github.com/veloworkai/velo/pull/261
    title: veloworkai/velo#261
---
Per PR #261 (merged 2026-12-13), recent real events are kept as test samples ([agent-evals-overview](/engineering/evals/agent-evals-overview.md)) only after an org admin agrees in Settings › Tests (`tests.collectEvents`). The setting records who agreed and when. The first draft let anyone in the org agree, and review changed it to admins only. A settings store can `refuse` an actor a value (a 403, checked before any store is written), and the switch is disabled for non-admins with an explanation. Any member can turn it off, which deletes the kept events.

## Timeline
- 2026-12-05: Consent narrowed from any member to an admin, with turn-off open to any member (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
- 2026-12-13: PR #261 merged with the admin-only consent rule in place (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261)).
