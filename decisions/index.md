# Notes

* [Only an admin can agree to keeping recent events for tests](/decisions/admin-consent-for-kept-test-events.md) - Per PR #261 (merged 2026-12-13), recent real events are kept as test samples (agent-evals-overview) only after an org admin agrees in Settings › Tests (tests.collectEvents).
* [Adopt React Router v7](/decisions/adopt-react-router-v7.md) - The web app runs on React Router v7 in framework mode.
* [Agent memories guard against poisoning with prompt wording, not a trust layer](/decisions/agent-memories-prompt-guards-not-trust-layer.md) - In agent-memories (PR #266, merged into main on 2026-12-08), agent-written memories are not restricted: an agent may write applies_to: org, and nothing checks that it holds for every agent.
* [Clone repos with a git child process, not isomorphic-git (veloworkai/velo#295)](/decisions/clone-repos-with-git-child-process.md) - The worker clones repos by running git as a child process (workspace/git-clone.ts), not with the in-process isomorphic-git library, which is removed.
* [Postgres is the only primary database](/decisions/drop-mongo.md) - All product data lives in Postgres.
* [Feature flags live in WorkOS](/decisions/feature-flags-in-workos.md) - Per-organization feature flags are WorkOS feature flags, read from the session token.
* [Idempotency keys on POST /payments](/decisions/idempotency-keys-for-payments.md) - Every POST /payments must carry an Idempotency-Key header.
* [The incident.io connector is read-only](/decisions/incident-io-connector-read-only.md) - Decision: the incident.io connector cannot write.
* [Inter is Velo's typeface; the overused-font design check is ignored for it](/decisions/inter-is-velos-typeface.md) - Velo's design system uses Inter for all text: packages/frontend/CLAUDE.md sets it, and root.tsx only loads it.
* [Keep archived runs listed, reading as archived](/decisions/keep-archived-runs-listed.md) - Archiving a run reclaims its compute and disk, not the record.
* [pnpm workspaces for JavaScript repos](/decisions/monorepo-with-pnpm.md) - JavaScript repos use pnpm workspaces. npm and yarn lockfiles are not committed.
* [Move the API from Prisma to Drizzle](/decisions/move-api-from-prisma-to-drizzle.md) - @velo/api moved from Prisma to Drizzle (drizzle-orm / drizzle-kit 1.0.0-rc.6, node-postgres) so the org doesn't take on Prisma 8.
* [One chat kit for every chat surface (veloworkai/velo#301)](/decisions/one-chat-kit-for-all-surfaces.md) - Every chat in the app uses one shared kit, so they all look and behave the same.
* [PostHog error-issue tool cannot reopen issues](/decisions/posthog-error-issue-tool-cannot-reopen.md) - In the PostHog connector's update_error_issue tool, an agent can only set an error issue to resolved or suppressed.
* [Read agent credentials past the secrets cache](/decisions/read-agent-credentials-fresh.md) - Agent inference credentials are read fresh, past the Infisical cache, on every wake.
* [Run agents on opencode instead of the Claude Agent SDK (veloworkai/velo#230)](/decisions/run-agents-on-opencode.md) - Merged into main on 2026-11-30 (veloworkai/velo#230): the agent container swaps the Claude Agent SDK for opencode, started as one opencode serve per wake and driven over @opencode/client.
* [Run now dispatches in the request, not through Temporal](/decisions/run-now-dispatches-in-request.md) - Merged in veloworkai/velo#245: the Agents page's Run now no longer goes through a Temporal workflow.
* [Sentry for error tracking](/decisions/sentry-for-error-tracking.md) - Errors from web-app and api report to Sentry (projects web-app and api).
* [Sessions table moves to uuid ids](/decisions/sessions-table-uuid-ids.md) - The sessions table moves from serial ids to uuid v7.
* [Take Tomer's design pass selectively (#247 replaces #243)](/decisions/take-tomer-design-pass-selectively.md) - Tomer's whole design-system branch (veloworkai/velo#243, by tomer-codo) was closed without merging.
* [Use dayjs, not moment](/decisions/use-dayjs-not-moment.md) - All date handling uses dayjs with the utc and timezone plugins. moment is removed from both repositories and repo-api, and native Date arithmetic is not allowed in new code.
* [Small Web tickets go to the Velo agent](/decisions/velo-agents-for-ticket-work.md) - Jira tickets in the WEB project labelled small are assigned to the Velo agent instead of a person.
* [Web Search For Agent Runs](/decisions/web-search-for-agent-runs.md) - Velo's api offers agent runs a web MCP scope with one tool, web.search, backed by Parallel's search API (fast mode, about $1 per 1,000 searches).
* [Weekly release train on Tuesdays](/decisions/weekly-release-train.md) - Production releases ship every Tuesday at 10:00 UTC from main.
