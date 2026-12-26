---
type: Decision
title: Small Web tickets go to the Velo agent
description: Jira tickets in the WEB project labelled small are assigned to the Velo agent instead of a person.
tags:
  - process
  - agents
generated:
  by: process:velo-librarian
  at: 2026-10-08
---
Jira tickets in the WEB project labelled `small` are assigned to the Velo agent instead of a person. The agent posts a plan, opens a PR, and a human reviews it like any other PR under [code-review-requirements](/policies/code-review-requirements.md).

Anything touching auth, billing or migrations stays with a person. Owner of the process: [maya-r](/people/maya-r.md).

## Timeline
- 2026-10-08: Pilot extended to all small WEB tickets after four merged PRs (Maya R, #eng).
- 2026-09-24: Pilot started on WEB (Maya R, #eng).
