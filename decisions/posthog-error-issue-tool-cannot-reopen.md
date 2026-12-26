---
type: Decision
title: PostHog error-issue tool cannot reopen issues
description: In the PostHog connector's update_error_issue tool, an agent can only set an error issue to resolved or suppressed.
tags:
  - posthog
  - connectors
  - agents
  - decision
generated:
  by: process:velo-librarian
  at: 2026-12-10
sources:
  - resource: https://github.com/veloworkai/velo/pull/267
    title: veloworkai/velo#267
---
In the PostHog connector's `update_error_issue` tool, an agent can only set an error issue to `resolved` or `suppressed`. It cannot reopen one. Reason: reopening may raise `$error_tracking_issue_reopened`, which is one of the three trigger events (`errorIssueCreated`, `errorIssueReopened`, `errorIssueSpiking`), and PostHog's internal events carry no actor. An agent's own write could therefore not be told from a real reopen, and could start agents. This follows from the related choice that `agent-identity.ts` has no PostHog case, so `actorIds` is always empty, and the tool set is kept write-disjoint from the triggers.

Writes (`update_error_issue`, `create_annotation`) appear in PostHog as the connected member, and the tool summaries say so.

Shipped in PR #267, merged 2026-12-10. See [posthog-connector](/engineering/api/posthog-connector.md).

## Timeline
- 2026-12-09: PR #267 limits `update_error_issue` to `resolved` and `suppressed` so an agent's write cannot retrigger itself (Nikita Turov / nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
- 2026-12-10: PR #267 merged; the limit is in effect (nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
