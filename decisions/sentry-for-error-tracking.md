---
type: Decision
title: Sentry for error tracking
description: Errors from web-app and api report to Sentry (projects web-app and api).
tags:
  - observability
generated:
  by: process:velo-librarian
  at: 2026-09-02
---
Errors from web-app and api report to Sentry (projects `web-app` and `api`). New and regressed issues are triaged by the incident agent, which follows [incident-severity-levels](/policies/incident-severity-levels.md) and posts in #incidents.

Vendor details: [vendor-sentry](/ops/vendor-sentry.md).

## Timeline
- 2026-09-02: Incident Triage agent wired to new and regressed issues (Dana K, #incidents).
