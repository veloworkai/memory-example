---
okf_version: '0.3'
title: Memory
description: What this organization knows about how it works.
---

# Decisions

* [Only an admin can agree to keeping recent events for tests](decisions/admin-consent-for-kept-test-events.md) - Per PR #261 (merged 2026-12-13), recent real events are kept as test samples (agent-evals-overview) only after an org admin agrees in Settings › Tests (tests.collectEvents).
* [Adopt React Router v7](decisions/adopt-react-router-v7.md) - The web app runs on React Router v7 in framework mode.
* [Agent memories guard against poisoning with prompt wording, not a trust layer](decisions/agent-memories-prompt-guards-not-trust-layer.md) - In agent-memories (PR #266, merged into main on 2026-12-08), agent-written memories are not restricted: an agent may write applies_to: org, and nothing checks that it holds for every agent.
* [Clone repos with a git child process, not isomorphic-git (veloworkai/velo#295)](decisions/clone-repos-with-git-child-process.md) - The worker clones repos by running git as a child process (workspace/git-clone.ts), not with the in-process isomorphic-git library, which is removed.
* [Postgres is the only primary database](decisions/drop-mongo.md) - All product data lives in Postgres.
* [Feature flags live in WorkOS](decisions/feature-flags-in-workos.md) - Per-organization feature flags are WorkOS feature flags, read from the session token.
* [Idempotency keys on POST /payments](decisions/idempotency-keys-for-payments.md) - Every POST /payments must carry an Idempotency-Key header.
* [The incident.io connector is read-only](decisions/incident-io-connector-read-only.md) - Decision: the incident.io connector cannot write.
* [Inter is Velo's typeface; the overused-font design check is ignored for it](decisions/inter-is-velos-typeface.md) - Velo's design system uses Inter for all text: packages/frontend/CLAUDE.md sets it, and root.tsx only loads it.
* [Keep archived runs listed, reading as archived](decisions/keep-archived-runs-listed.md) - Archiving a run reclaims its compute and disk, not the record.
* [pnpm workspaces for JavaScript repos](decisions/monorepo-with-pnpm.md) - JavaScript repos use pnpm workspaces. npm and yarn lockfiles are not committed.
* [Move the API from Prisma to Drizzle](decisions/move-api-from-prisma-to-drizzle.md) - @velo/api moved from Prisma to Drizzle (drizzle-orm / drizzle-kit 1.0.0-rc.6, node-postgres) so the org doesn't take on Prisma 8.
* [One chat kit for every chat surface (veloworkai/velo#301)](decisions/one-chat-kit-for-all-surfaces.md) - Every chat in the app uses one shared kit, so they all look and behave the same.
* [PostHog error-issue tool cannot reopen issues](decisions/posthog-error-issue-tool-cannot-reopen.md) - In the PostHog connector's update_error_issue tool, an agent can only set an error issue to resolved or suppressed.
* [Read agent credentials past the secrets cache](decisions/read-agent-credentials-fresh.md) - Agent inference credentials are read fresh, past the Infisical cache, on every wake.
* [Run agents on opencode instead of the Claude Agent SDK (veloworkai/velo#230)](decisions/run-agents-on-opencode.md) - Merged into main on 2026-11-30 (veloworkai/velo#230): the agent container swaps the Claude Agent SDK for opencode, started as one opencode serve per wake and driven over @opencode/client.
* [Run now dispatches in the request, not through Temporal](decisions/run-now-dispatches-in-request.md) - Merged in veloworkai/velo#245: the Agents page's Run now no longer goes through a Temporal workflow.
* [Sentry for error tracking](decisions/sentry-for-error-tracking.md) - Errors from web-app and api report to Sentry (projects web-app and api).
* [Sessions table moves to uuid ids](decisions/sessions-table-uuid-ids.md) - The sessions table moves from serial ids to uuid v7.
* [Take Tomer's design pass selectively (#247 replaces #243)](decisions/take-tomer-design-pass-selectively.md) - Tomer's whole design-system branch (veloworkai/velo#243, by tomer-codo) was closed without merging.
* [Use dayjs, not moment](decisions/use-dayjs-not-moment.md) - All date handling uses dayjs with the utc and timezone plugins. moment is removed from both repositories and repo-api, and native Date arithmetic is not allowed in new code.
* [Small Web tickets go to the Velo agent](decisions/velo-agents-for-ticket-work.md) - Jira tickets in the WEB project labelled small are assigned to the Velo agent instead of a person.
* [Web Search For Agent Runs](decisions/web-search-for-agent-runs.md) - Velo's api offers agent runs a web MCP scope with one tool, web.search, backed by Parallel's search API (fast mode, about $1 per 1,000 searches).
* [Weekly release train on Tuesdays](decisions/weekly-release-train.md) - Production releases ship every Tuesday at 10:00 UTC from main.

# Engineering

* [Agent access: who reaches an agent (agent_access)](engineering/api/agent-access.md) - Merged in veloworkai/velo#274 (2026-12-18). agent_access rows say who reaches an agent: everyone, or the people listed.
* [Agent card status is dated by the run it speaks of](engineering/api/agent-card-status-time.md) - An agent's card status comes from its instances: running if any instance is RUNNING, else error if any is FAILED (an unresolved failure stays flagged, even when newer runs completed on another instance), else idle.
* [Agent composer: trigger filters and kept scope](engineering/api/agent-composer-trigger-filters.md) - The builder's assistant (the agent composer) can add and remove trigger filters on an agent's trigger events.
* [Agent memories - known limits and rollout caution](engineering/api/agent-memories-gotchas.md) - Per PR #266 (merged 2026-12-08), the author lists these known limits of agent-memories.
* [Agent memories live in the vault's agent-memories folder](engineering/api/agent-memories.md) - No migration, new table or feature flag.
* [API database layer (Drizzle)](engineering/api/api-database-drizzle.md) - Schema: one file per domain in packages/api/src/shared/modules/db/schema/, plus relations.ts.
* [Asana assignment trigger fires only for the agent's tasks](engineering/api/asana-assignment-trigger.md) - Before it, the Asana "assigned" trigger matched every assignee change in the workspace, to anyone, including an unassignment.
* [Auth sessions](engineering/api/auth-sessions.md) - Sessions are rows in the sessions table, valid for 24 hours, refreshed on use.
* [AuthKit tokens: the audience check is the security boundary](engineering/api/authkit-audience-check.md) - For AuthKit OAuth tokens on Velo's MCP endpoints, the aud (audience) check, not the signature, is the security boundary.
* [The builder's "Everything" reach is stored as no pick](engineering/api/builder-everything-reach.md) - In the agent builder, a connector with no resources picked means "reaches every resource, new ones included" and is shown as Everything.
* [Chat ask_options: assistants ask the person to choose (veloworkai/velo#301)](engineering/api/chat-ask-options-tool.md) - ask_options is a local chat tool any chat agent may offer (askOptionsTool, exported from @/chat).
* [Connector events that need setting up (eventsUnavailable)](engineering/api/connector-events-unavailable.md) - A connector whose events reach Velo only after a step the customer takes at the vendor overrides ConnectorBase.eventsUnavailable(metadata).
* [Agent definitions name connector resources by external id, not row id](engineering/api/connector-resource-ids-in-agent-definitions.md) - list_connector_resources (platform-api) returns each resource's external id as id and Velo's own row id as resourceId.
* [Connector webhook health on cards](engineering/api/connector-webhook-health.md) - As of PR #268 (merged to main 2026-12-11), Velo cannot ask most vendors which event types a customer subscribed a webhook to, so it records what arrives and shows it on the connector card (last webhook received, in the footer) and in the…
* [Data-table computed values: filterable with eq/ne only](engineering/api/data-table-computed-values.md) - GET /tables/:key serves any table in DATA_TABLE_REGISTRY.
* [Data-table measures: shown-only numeric values per row](engineering/api/data-table-measures.md) - GET /tables/:key definitions may carry measures beside the boolean computed values (data-table-computed-values).
* [Data-table queries always end their order on the row id](engineering/api/data-table-stable-ordering.md) - GET /tables/:key ends every order on the row's id (orderOf in packages/api/src/data-table/data-table.utils.ts): the caller's sort rules first, then id ascending.
* [dayjs timezone: subtract before startOf('day') across DST](engineering/api/dayjs-timezone-window-dst.md) - Gotcha with dayjs's timezone plugin (see use-dayjs-not-moment): dayjs().tz(tz).startOf('day').subtract(N, 'day') keeps the UTC offset through subtract, so a window that crosses a DST change starts an hour off local midnight.
* [Demo seed: one failed Standup Digest a month, on a weekday](engineering/api/demo-seed-standup-failure.md) - The demo seed (packages/api/src/demo-seed/seed/scenarios-standup.ts) schedules one Standup Digest per weekday and fails exactly one a month, so the Overview's "Needs attention" card has a failed run to show.
* [Demo seed: one story per tenant (Acme and EY)](engineering/api/demo-seed-stories.md) - Demo data (packages/api/src/demo-seed) is one "story" per demo tenant.
* [The Dreamer's fifth phase, Curate, tidies agent memories](engineering/api/dreamer-curate-phase.md) - Since PR #266 merged (2026-12-08), the Dreamer's maintenance run (weekly, Sunday 03:00 UTC) has five phases instead of four (Survey, Dig, Reconcile, Publish, Curate).
* [Tax Prep (EY demo): a request-assistance loop that asks a person and never files](engineering/api/ey-tax-prep-request-assistance-loop.md) - Per PR #264 (merged to main 2026-12-13), the EY demo story (demo-seed-stories) has a fourth agent, Tax Prep (taxPrep, role "Tax preparer", model sonnet).
* [A step's only exit takes no condition](engineering/api/flow-step-exit-conditions.md) - In an agent's flow graph, a step with a single exit takes that exit as soon as the step's turn ends.
* [GitHub connector: choosing which installation to connect](engineering/api/github-connector-installation-resolution.md) - A GitHub connection's externalAccountId is the GitHub App installation id (buildExchangeInstallationResult sets it to String(data.id) from GET /app/installations/{id}).
* [Google Cloud connector: impersonation chain, read-only tools, alert webhook](engineering/api/google-cloud-connector.md) - As of PR #270 (merged to main 2026-12-13), Velo has a read-only Google Cloud connector (google_cloud).
* [incident.io connector](engineering/api/incident-io-connector.md) - As of PR #268 (merged to main 2026-12-11), the incident.io connector is a Tier 3 api-key connector, read-only (incident-io-connector-read-only).
* [incident.io events: routing, ignored modes and what Memory harvests](engineering/api/incident-io-events.md) - As of PR #268 (merged to main 2026-12-11), incident.io events that can start an agent are incidentDeclared, incidentStatusChanged, followUpCreated, alertFired and escalationCreated. incidentUpdated and alertResolved are drive-only.
* [Infisical secrets cache is per process](engineering/api/infisical-secrets-cache.md) - Infisical secrets are cached per process for 5 minutes (SECRETS_CACHE_TTL), with in-flight fetch dedup.
* [Jira inbound webhook renewal](engineering/api/jira-inbound-webhook-renewal.md) - Atlassian deletes a Jira dynamic webhook 30 days after it is registered or extended, after which Jira triggers silently stop.
* [Mail triggers: sender address is routing, standing is identity](engineering/api/mail-sender-standing-vs-address-filter.md) - When filtering a mail trigger (Email, Gmail, Outlook received), the sender field is the From header as the sender wrote it.
* [Starting any agent by hand (POST /agents/:id/run, dispatchManual)](engineering/api/manual-agent-start.md) - Merged in veloworkai/velo#274 (2026-12-18).
* [Stateless MCP: GET streams need a lifetime](engineering/api/mcp-stateless-get-streams.md) - On the person-facing MCP endpoints (/mcp/user, and /mcp/platform from veloworkai/velo#252), GET is served rather than rejected, because Claude Code 2.1.84+ opens a GET SSE stream on connect and treats a 405 as a failed server.
* [Every MCP tool declares an effect: read or write](engineering/api/mcp-tool-effect.md) - Per PR #261 (merged 2026-12-13), every @McpTool must declare effect: 'read' | 'write'.
* [Memory Activity: the collected-events chart and a run's Events column](engineering/api/memory-activity-events.md) - The Memory Activity page charts what collecting received over the last 30 days: one bar per day in the viewer's time zone, stacked by platform.
* [Memory's collecting skips events written by bots by default](engineering/api/memory-collecting-skips-bots.md) - Memory's collecting (the events the Librarian gathers) skips events written by bots by default.
* [Memory's events setting: no selection follows every useful event](engineering/api/memory-events-selection-default.md) - In Settings > Memory > Events an org picks which events Memory collects.
* [Organization logo setting](engineering/api/organization-logo.md) - An org sets its logo in Settings › General as a link, never an upload. general.logoUrl is a registry setting, https only (LogoUrlSchema), stored in organization_settings.logo_url through the branding settings store (Drizzle migration…
* [Overview: the month-end spend forecast (GET /overview `month`)](engineering/api/overview-month-forecast.md) - GET /overview returns a month object, { costUsd, forecastUsd, previousCostUsd }, for the calendar month in the viewer's time zone, whatever date range is picked.
* [Pagination conventions](engineering/api/pagination-conventions.md) - List endpoints use cursor pagination: ?cursor=<opaque>&limit=<1..100>, default 25, and return nextCursor or null.
* [Platform API sign-in and attribution](engineering/api/platform-api-auth.md) - The Platform API (platform-api, shipped in veloworkai/velo#252, merged 2026-12-02) takes Authorization: Bearer with one of two credentials: a WorkOS API key (created in Settings › API keys; WorkOS validates it and Velo stores nothing…
* [Platform API reference page (/v1/docs, Scalar)](engineering/api/platform-api-reference-page.md) - GET /v1/docs (public) renders the Platform API's OpenAPI document with Scalar, so a key can be pasted and an operation tried (platform-api).
* [Platform API (REST, OpenAPI, MCP)](engineering/api/platform-api.md) - Velo's Platform API lets people and scripts outside the app manage their organization's Velo.
* [PostHog alerts setup: Velo adds the destinations](engineering/api/posthog-alerts-setup-flow.md) - Velo can add its alert destination to PostHog projects itself, or remove it, after a one-time authorization with the alerts client (hog_function:write).
* [PostHog connector](engineering/api/posthog-connector.md) - The PostHog connector is live: PR #267 merged to main on 2026-12-10.
* [PostHog disconnect leaves destinations behind](engineering/api/posthog-disconnect-leaves-destinations.md) - Disconnecting PostHog wipes /organizations/<org>/posthog/ in the vault, both webhook secrets included.
* [How Velo knows PostHog events are arriving](engineering/api/posthog-events-delivery-visibility.md) - Velo cannot see a PostHog destination someone added by hand, so it learns from deliveries (shipped in PR #267, merged 2026-12-10).
* [PostHog reads are sanitized by allowlist](engineering/api/posthog-read-sanitization.md) - What a PostHog tool returns to an agent is built from allowlists (posthog-sanitize.ts), not by stripping fields, so a field PostHog adds later does not reach the agent.
* [PostHog refresh token rotation](engineering/api/posthog-refresh-token-rotation.md) - PostHog rotates the refresh token on every use and retires the old one after a short grace.
* [PostHog webhook signing secrets](engineering/api/posthog-webhook-signing-secrets.md) - PostHog error-tracking alerts reach Velo at POST /webhooks/posthog?organizationId=<org>, signed with Standard Webhooks (5-minute timestamp tolerance).
* [Priority connector: what it covers, and why the manufacturing demo's Priority is staged](engineering/api/priority-connector.md) - Per docs/manufacturing-demo/README.md in veloworkai/velo#300 (open, unmerged when recorded).
* [API rate limiting](engineering/api/rate-limiting.md) - Public endpoints are limited per API key: 100 requests per 10 seconds, 5,000 per hour.
* [acme/api](engineering/api/repo-api.md) - Node + Express API and background workers.
* [Roles and permissions: Operator, Builder, Admin](engineering/api/roles-and-permissions.md) - Merged in veloworkai/velo#275 (2026-12-18).
* [Run archive state is the pair archived_at + recovered_at](engineering/api/run-archive-state.md) - Whether a run's instance is archived is a question about two nullable timestamps, and neither alone is the answer.
* [workflow.ask: an agent asks a person to choose (veloworkai/velo#301)](engineering/api/run-ask-question.md) - workflow.ask is a tool on the run's workflow MCP surface, beside advance, wait, where and history.
* [Files attached to a run message (agent_event_files, workflow.download_file)](engineering/api/run-chat-files.md) - A person can add files to a run's message box by paperclip, drop or paste: up to 5 files, 10 MB each and 15 MB per message.
* [Deleting a run (DELETE /runs/tasks/:id): hidden, not erased](engineering/api/run-delete.md) - Every run's ⋯ menu offers Delete run after a confirm, archived runs included.
* [A live run's cost grows as it works (live_cost_usd, velo_usage)](engineering/api/run-live-spend.md) - The agent container reports its running query's spend so far as a velo_usage snapshot (a replacement, not a delta) into live_cost_usd / live_model_usage on the run's row in agent_instance_runs, so a live run's cost and tokens grow while…
* [Stopping a run without archiving it (POST /runs/tasks/:id/stop)](engineering/api/run-stop.md) - While an agent is at work on a run, a Stop button takes Send's place in the run's message box (typing brings Send back).
* [Settings schedules are UTC only](engineering/api/settings-schedules-utc.md) - Schedule settings (runs.watchSchedule, memory.tidySchedule) are ScheduleSchema values, and the API refuses any timezone but UTC.
* [Trigger event filters (conditions on an event's facts)](engineering/api/trigger-event-filters.md) - Introduced in PR #271 (merged 2026-12-15) and extended to every trigger connector in PR #273 (merged 2026-12-16): an agent's trigger can put conditions on the event that wakes it, for example "only mail from a colleague whose subject…
* [A trigger's scope follows the agent's reach (scopable / followsReach)](engineering/api/trigger-follows-agent-reach.md) - Merged in PR #271 (2026-12-15): the agent pane's resource checklist (the "reach", definition.context) is the one place a connector's resources are picked.
* [Webhook delivery](engineering/api/webhook-delivery.md) - Outbound webhooks are queued and sent by the delivery worker.
* [Agent monthly spend limit and how a wake is refused](engineering/billing/agent-spend-limit.md) - Every agent can carry a monthly spend limit: agents.monthly_spend_limit_usd, a nullable double precision, in USD per UTC calendar month.
* [How an organization’s plan is resolved](engineering/billing/plan-resolution.md) - resolvePlan(org) in src/billing/plan.ts returns the org's active subscription plan, or the trial plan when the org has no subscription.
* [Seat usage](engineering/billing/seat-usage.md) - Seats are counted as active members, excluding pending invites.
* [Stripe customer sync](engineering/billing/stripe-customer-sync.md) - Every org has one Stripe customer, created lazily on first checkout and stored as orgs.stripe_customer_id.
* [Agent evals: testing a draft before it is deployed](engineering/evals/agent-evals-overview.md) - In the builder's Test panel you try the draft on a recent real event, keep a run as a test case, and run the cases on saved or live reads against both the draft and the deployed version.
* [A new agent's tests live on a hidden DRAFT agent row](engineering/evals/eval-draft-agent-row.md) - Per PR #261 (merged 2026-12-13), test cases belong to an agent (agent-evals-overview).
* [Test runs are not the org's work: kept out of reports and limits](engineering/evals/eval-runs-excluded-from-reports.md) - Per PR #261 (merged 2026-12-13), a test run (agent-evals-overview) never counts against the plan's monthly run count (runs_per_month, here or in prepareTurn) or an agent's spend limit (agent-spend-limit). productionInstanceSql() /…
* [Eval sandbox: what a test run records, replays and refuses](engineering/evals/eval-sandbox.md) - Per PR #261 (merged 2026-12-13), test runs (agent-evals-overview) call tools through the MCP sandbox EVAL_SANDBOX.
* [Dependency pins: TypeScript 6 in the API, Drizzle on rc.6](engineering/infra/dependency-pins.md) - When the velo repo is upgraded "to latest", two dependencies are deliberately held back.
* [Deploy pipeline](engineering/infra/deploy-pipeline.md) - GitHub Actions builds images on merge to main, pushes them to ECR, and the release workflow in repo-infra rolls ECS services one at a time.
* [Dev Public Tunnel](engineering/infra/dev-public-tunnel.md) - The dev tunnel that receives vendor webhooks and OAuth callbacks is the developer machine's Tailscale Funnel.
* [Dev Worktree Gotchas](engineering/infra/dev-worktree-gotchas.md) - Gotchas for the worktree stacks merged into main on 2026-12-02 as veloworkai/velo PR #248.
* [Dev Worktree Stacks](engineering/infra/dev-worktree-stacks.md) - Merged into main on 2026-12-02 as veloworkai/velo PR #248 (authored by Nikita Turov, merged by shahafa): a git worktree can run the whole Velo app beside the main checkout, each on its own ports with its own Postgres and Temporal.
* [Environments](engineering/infra/environments.md) - Three environments: dev (per-developer, local Docker), staging (auto-deploys main), production (Tuesday train, weekly-release-train).
* [Postgres connection limits](engineering/infra/postgres-connection-limits.md) - Production Postgres allows 400 connections.
* [acme/infra](engineering/infra/repo-infra.md) - Terraform for AWS and the release workflow.
* [Temporal UI blank in Chrome 158+ (fixed by 2.58.1)](engineering/infra/temporal-ui-chrome-csp.md) - The Temporal operator UI (http://temporal.velo.internal:8080) rendered a blank page in Chrome 158+ on temporalio/ui 2.55.0.
* [Repositories](engineering/repositories.md) - acme/web-app: the customer-facing React app.
* [Sign-in session cookie must stay under 4096 bytes](engineering/web/auth-session-cookie-size.md) - The web app's sign-in session cookie (wos-session, AuthKit's session) must stay under the browser's 4096-byte limit.
* [Route chunks and deploys](engineering/web/chunk-loading.md) - Each route is its own chunk (adopt-react-router-v7).
* [Connector blurbs (BLURB_BY_SLUG)](engineering/web/connector-blurbs.md) - BLURB_BY_SLUG in packages/frontend/app/connectors/utils/connectorDescription.ts holds one line per connector slug saying what agents do on that platform.
* [Connector catalog: categories, coming-soon rows and the /connectors fallback](engineering/web/connector-catalog.md) - The connector catalog is the connectors table, seeded by migrations (see api-database-drizzle).
* [CSV exports](engineering/web/csv-exports.md) - Table exports are generated server-side and streamed; the web app never builds a CSV in the browser.
* [Custom connector Add goes to hello@velowork.io](engineering/web/custom-connector-add.md) - The Connectors catalog ends with a custom-connector box.
* [DataTable: select and facet filters live in the column header](engineering/web/data-table-header-filters.md) - Since veloworkai/velo#291 (merged 2026-12-19), every DataTable puts its select and facet filters in the column header as a funnel icon, shown on hover and always while a filter is set (with the count of selected values).
* [Date parsing differs in Safari](engineering/web/date-handling-safari.md) - Safari parses new Date('2026-10-09 10:00') (a space instead of T) as Invalid Date, while Chrome accepts it.
* [Design system](engineering/web/design-system.md) - Needs filling: where components live, how tokens are defined, and the dark-mode chart colours decision (WEB-437).
* [Frontend: shared providers and hooks live in shared/hooks](engineering/web/frontend-shared-hooks-location.md) - In packages/frontend, the app-wide providers and their hooks live under app/shared/hooks/, not as loose files in app/shared/.
* [Graph canvas zoom: crisp at rest, cheap per step](engineering/web/graph-canvas-zoom.md) - The graph canvas (app/shared/components/graph) is shared by the agent builder, a run's graph and Memory, so a change to its zoom reaches all three.
* [Frontend tests always install their own matchMedia stub](engineering/web/jsdom-matchmedia-test-setup.md) - The frontend test setup (packages/frontend/app/shared/testing/setup.ts) always replaces window.matchMedia with its own stub, which matches prefers-reduced-motion: reduce and no other query.
* [Memory page: Connect your agent guide (Memory MCP URL)](engineering/web/memory-mcp-connect-guide.md) - Every Memory page that has a vault gets a "Connect your agent" button in the page bar (MemoryMcpGuide; not offered while there is no vault).
* [open-bot-avatar 0.5: imported materials, and destroy() blanks the canvas](engineering/web/open-bot-avatar-0-5-gotchas.md) - Two behaviour changes in open-bot-avatar 0.5 (the bot avatars shown in the Runs list, the agent builder and the Look detail) bit the upgrade.
* [Messaging an agent run (veloworkai/velo#244)](engineering/web/run-messages.md) - A person can write to an agent run from its run page.
* [Watch in Settings › Runs (not renamed Run Monitor)](engineering/web/run-monitor.md) - Watch keeps its name on screen.
* [Runs page: how often it reads (polling, retries, grouped sections)](engineering/web/runs-page-reads.md) - Since veloworkai/velo#283 the Runs page reads less.
* [Solar icon gotchas (close X size, hollow menu dots)](engineering/web/solar-icon-gotchas.md) - The frontend's icons come from Solar (@solar-icons/react/linear).
* [Stuck runs (proposed, not adopted)](engineering/web/stuck-runs.md) - A "stuck" run status was proposed in veloworkai/velo#243, which was closed without merging. #247 deliberately left out the "stuck" run status and its backend, so as of #247 it is not part of the app.
* [Text cut with an ellipsis shows a tooltip (TextWithTooltip)](engineering/web/text-with-tooltip.md) - Text the frontend cuts with an ellipsis shows the whole text in a tooltip on hover, and only while it is cut.

# Ops

* [How to request access to a tool](ops/access-requests-howto.md) - Ask in #it-help with the tool, the level you need and why.
* [Known issue: ChunkLoadError after deploys](ops/incident-2026-09-chunk-load-errors.md) - Users with the app open during a deploy hit ChunkLoadError when navigating, because old chunk hashes are gone.
* [Incident 2026-10-14: trial orgs crash on the billing page](ops/incident-2026-10-14-trial-billing-crash.md) - From 08:14 to 11:40 UTC, organizations still on a trial got a 500 on the billing page: TypeError: Cannot read properties of undefined (reading 'plan') (Sentry API-3F2).
* [Incident 2026-10-30: database connection timeouts](ops/incident-2026-10-30-db-connection-timeouts.md) - The API exhausted Postgres connections after a deploy doubled worker replicas (connect ETIMEDOUT, Sentry API-2ZQ, regressed).
* [incident.io setup: customer steps and gotchas](ops/incident-io-setup.md) - As of PR #268 (merged to main 2026-12-11), a customer connects incident.io with an API key and one webhook endpoint.
* [Incident: prod worker hung on an in-process git clone](ops/incident-worker-hang-in-process-git-clone.md) - A memory-collecting run sat in setup for over an hour and hung the whole prod worker.
* [Memory health](ops/memory-health.md) - What the latest memory maintenance pass found, changed and left for a person.
* [PostHog setup: operator and customer](ops/posthog-setup.md) - Operator (registering Velo's OAuth clients).
* [Driving the Priority demo tenant: what bites](ops/priority-demo-tenant-gotchas.md) - From docs/manufacturing-demo/ in veloworkai/velo#300 (open, unmerged when recorded).
* [Runbook: change the demo reseed orgs in production](ops/runbook-demo-seed-reseed.md) - Production reseeds its demo orgs every day at 03:00 UTC.
* [Runbook: production deploy](ops/runbook-deploy.md) - Confirm main is green and no deploy-freeze is active.
* [Runbook: deploying the Prisma to Drizzle switch (and rolling it back)](ops/runbook-drizzle-migration-deploy.md) - Steps for the one-time cutover (see move-api-from-prisma-to-drizzle).
* [Runbook: enable the Platform API on a deployment](ops/runbook-enable-platform-api.md) - What must be configured before the Platform API (platform-api) works end to end, as listed in veloworkai/velo#252 (merged into main on 2026-12-02; the author had not yet tried a call with a real key or OAuth token, which needs this setup).
* [Runbook: roll back a release](ops/runbook-rollback.md) - Re-run the release workflow with the previous tag.
* [Runbook: rotate a customer API key](ops/runbook-rotate-api-keys.md) - Customers rotate keys without downtime: create the new key, deploy it, then revoke the old one.
* [Runbook: redeliver customer webhooks](ops/runbook-webhook-redelivery.md) - When a customer reports missing webhooks.
* [Vendor Parallel](ops/vendor-parallel.md) - Parallel provides the search API behind the agent web.search tool (see web-search-for-agent-runs).
* [Vendor: Sentry](ops/vendor-sentry.md) - Organization acme on sentry.io (US region).
* [Vendor: Stripe](ops/vendor-stripe.md) - Payments and subscriptions.

# People

* [Avi B](people/avi-b.md) - Owns #support-escalations and the escalation triage process.
* [Code review roster](people/code-review-roster.md) - Required reviewers by area: web routing and bundling → omer-l; API routes → dana-k; payments → noa-s; migrations → yossi-m; billing → tal-g.
* [Dana K](people/dana-k.md) - Staff engineer on the API team.
* [Maya R](people/maya-r.md) - Engineering manager for Web and API.
* [Noa S](people/noa-s.md) - Owns the payments API and idempotency-keys-for-payments.
* [Omer L](people/omer-l.md) - Senior engineer, web platform.
* [On-call rotation](people/on-call-rotation.md) - One-week shifts, handoff Monday 09:00 UTC in #incidents.
* [Tal G](people/tal-g.md) - DRI for plan-resolution and seat-usage.
* [Yossi M](people/yossi-m.md) - Owns Postgres, deploy-pipeline and environments.

# Policies

* [Code review requirements](policies/code-review-requirements.md) - Every PR to main needs one approval from a human on the code-review-roster for the area it touches.
* [Customer data access](policies/customer-data-access.md) - Production customer data is read only for a named support ticket or incident, through the read replica, and the query is logged.
* [Deploy freeze](policies/deploy-freeze.md) - No production deploys from 2026-11-26 to 2026-11-30 (Black Friday) or from 2026-12-23 to 2027-01-02.
* [Incident severity levels](policies/incident-severity-levels.md) - SEV1: checkout, login or the API is down for many customers; page on-call immediately.
* [Database migration approval](policies/migration-approval.md) - A migration must be reversible or idempotent, and must not drop a column in the same release that stops writing it. yossi-m approves every migration PR.
* [Secrets handling](policies/secrets-handling.md) - Secrets live in the vault, never in code, tickets, Slack or this vault.
* [UI copy conventions](policies/ui-copy-conventions.md) - Each settings row's (i) tooltip is capped at 16 words, about two lines a person reads without stopping, and the settings copy is kept short.
