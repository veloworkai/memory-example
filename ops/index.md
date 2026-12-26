# Notes

* [How to request access to a tool](/ops/access-requests-howto.md) - Ask in #it-help with the tool, the level you need and why.
* [Known issue: ChunkLoadError after deploys](/ops/incident-2026-09-chunk-load-errors.md) - Users with the app open during a deploy hit ChunkLoadError when navigating, because old chunk hashes are gone.
* [Incident 2026-10-14: trial orgs crash on the billing page](/ops/incident-2026-10-14-trial-billing-crash.md) - From 08:14 to 11:40 UTC, organizations still on a trial got a 500 on the billing page: TypeError: Cannot read properties of undefined (reading 'plan') (Sentry API-3F2).
* [Incident 2026-10-30: database connection timeouts](/ops/incident-2026-10-30-db-connection-timeouts.md) - The API exhausted Postgres connections after a deploy doubled worker replicas (connect ETIMEDOUT, Sentry API-2ZQ, regressed).
* [incident.io setup: customer steps and gotchas](/ops/incident-io-setup.md) - As of PR #268 (merged to main 2026-12-11), a customer connects incident.io with an API key and one webhook endpoint.
* [Incident: prod worker hung on an in-process git clone](/ops/incident-worker-hang-in-process-git-clone.md) - A memory-collecting run sat in setup for over an hour and hung the whole prod worker.
* [Memory health](/ops/memory-health.md) - What the latest memory maintenance pass found, changed and left for a person.
* [PostHog setup: operator and customer](/ops/posthog-setup.md) - Operator (registering Velo's OAuth clients).
* [Driving the Priority demo tenant: what bites](/ops/priority-demo-tenant-gotchas.md) - From docs/manufacturing-demo/ in veloworkai/velo#300 (open, unmerged when recorded).
* [Runbook: change the demo reseed orgs in production](/ops/runbook-demo-seed-reseed.md) - Production reseeds its demo orgs every day at 03:00 UTC.
* [Runbook: production deploy](/ops/runbook-deploy.md) - Confirm main is green and no deploy-freeze is active.
* [Runbook: deploying the Prisma to Drizzle switch (and rolling it back)](/ops/runbook-drizzle-migration-deploy.md) - Steps for the one-time cutover (see move-api-from-prisma-to-drizzle).
* [Runbook: enable the Platform API on a deployment](/ops/runbook-enable-platform-api.md) - What must be configured before the Platform API (platform-api) works end to end, as listed in veloworkai/velo#252 (merged into main on 2026-12-02; the author had not yet tried a call with a real key or OAuth token, which needs this setup).
* [Runbook: roll back a release](/ops/runbook-rollback.md) - Re-run the release workflow with the previous tag.
* [Runbook: rotate a customer API key](/ops/runbook-rotate-api-keys.md) - Customers rotate keys without downtime: create the new key, deploy it, then revoke the old one.
* [Runbook: redeliver customer webhooks](/ops/runbook-webhook-redelivery.md) - When a customer reports missing webhooks.
* [Vendor Parallel](/ops/vendor-parallel.md) - Parallel provides the search API behind the agent web.search tool (see web-search-for-agent-runs).
* [Vendor: Sentry](/ops/vendor-sentry.md) - Organization acme on sentry.io (US region).
* [Vendor: Stripe](/ops/vendor-stripe.md) - Payments and subscriptions.
