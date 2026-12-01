---
id: runbook-enable-platform-api
title: "Runbook: enable the Platform API on a deployment"
tags: [ops, runbook, auth, mcp]
updated: 2026-12-01
sources:
  - https://github.com/veloworkai/velo/commit/0b895484c2849abe8fe5c8e726e68cb15cca10af
  - https://github.com/veloworkai/velo/pull/252
---
What must be configured before the Platform API ([[platform-api]]) works end to end, as listed in veloworkai/velo#252 (open on 2026-12-01; the author had not yet tried a call with a real key or OAuth token, which needs this setup).

Order matters: deploy veloworkai/velo#252 before adding `widgets:api-keys:manage` to the production admin role. Without the sign-in cookie fix in that PR, the added permission makes an admin's session cookie exceed the browser limit and admins can no longer sign in ([[auth-session-cookie-size]]). Everyone signs in once more after that deploy, because existing sessions are in the old cookie format.

WorkOS dashboard:
1. Turn on API Keys for the environment.
2. Make sure the `admin` role has the `widgets:api-keys:manage` permission; the Settings › API keys widget needs it, and only admins see the widget. Add it only after the deploy above.
3. Register `https://<api host>/mcp/platform` as a Resource Indicator. Only OAuth needs this; API keys work without it ([[authkit-audience-check]]).
4. The frontend origin must be an allowed web origin (CORS), as it already is for the Users widget.

Deploy config:
- `WORKOS_PLATFORM_MCP_RESOURCE` is derived in `infra/modules/secrets/main.tf` whenever `workos_authkit_domain` is set; run `tofu plan` / `tofu apply` for the secrets module.
- `WORKOS_API_KEY` must be set on the API (it already is wherever the Users page works). Without it every API key is refused.
- Locally, set `WORKOS_PLATFORM_MCP_RESOURCE` in `packages/api/.env` if you want OAuth. With it unset, `/mcp/platform` and `/v1` accept only API keys.

Try it: create a key in Settings › API keys, then `curl -H "Authorization: Bearer <key>" https://<api host>/v1/agents`, or open `/v1/docs`, or connect an MCP client to `/mcp/platform` ([[platform-api-auth]]).

## Timeline
- 2026-12-01: Setup steps listed in the PR description (Shahaf Shaked, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
- 2026-12-01: Added the deploy-order requirement (deploy the PR before granting `widgets:api-keys:manage` to the production admin role) from the PR description (Shahaf Shaked, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
