---
type: Runbook
title: "Runbook: enable the Platform API on a deployment"
description: What must be configured before the Platform API (platform-api) works end to end, as listed in veloworkai/velo#252 (merged into main on 2026-12-02; the author had not yet tried a call with a real key or OAuth token, which needs this setup).
tags:
  - ops
  - runbook
  - auth
  - mcp
generated:
  by: process:velo-librarian
  at: 2026-12-02
sources:
  - resource: https://github.com/veloworkai/velo/commit/0b895484c2849abe8fe5c8e726e68cb15cca10af
  - resource: https://github.com/veloworkai/velo/pull/252
    title: veloworkai/velo#252
---
What must be configured before the Platform API ([platform-api](/engineering/api/platform-api.md)) works end to end, as listed in veloworkai/velo#252 (merged into `main` on 2026-12-02; the author had not yet tried a call with a real key or OAuth token, which needs this setup).

Order matters: #252 asked for it to be deployed before adding `widgets:api-keys:manage` to the production admin role. Without the sign-in cookie fix in that PR, the added permission makes an admin's session cookie exceed the browser limit and admins can no longer sign in ([auth-session-cookie-size](/engineering/web/auth-session-cookie-size.md)). Everyone signs in once more after that deploy, because existing sessions are in the old cookie format. (conflicting reports — see timeline: PR #253 said the Admin role had already gained `widgets:*:manage` permissions in staging and production on 2026-12-01, so check which environments already have the permission before relying on this order.)

WorkOS dashboard:
1. Turn on API Keys for the environment.
2. Make sure the `admin` role has the `widgets:api-keys:manage` permission; the Settings › API keys widget needs it, and only admins see the widget. Add it only after the deploy above.
3. Register `https://<api host>/mcp/platform` as a Resource Indicator. Only OAuth needs this; API keys work without it ([authkit-audience-check](/engineering/api/authkit-audience-check.md)).
4. The frontend origin must be an allowed web origin (CORS), as it already is for the Users widget.

Deploy config:
- `WORKOS_PLATFORM_MCP_RESOURCE` is derived in `infra/modules/secrets/main.tf` whenever `workos_authkit_domain` is set; run `tofu plan` / `tofu apply` for the secrets module.
- `WORKOS_API_KEY` must be set on the API (it already is wherever the Users page works). Without it every API key is refused.
- Locally, set `WORKOS_PLATFORM_MCP_RESOURCE` in `packages/api/.env` if you want OAuth. With it unset, `/mcp/platform` and `/v1` accept only API keys.

Try it: create a key in Settings › API keys, then `curl -H "Authorization: Bearer <key>" https://<api host>/v1/agents`, or open `/v1/docs`, or connect an MCP client to `/mcp/platform` ([platform-api-auth](/engineering/api/platform-api-auth.md)).

## Timeline
- 2026-12-01: Setup steps listed in the PR description (Shahaf Shaked, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
- 2026-12-01: Added the deploy-order requirement (deploy the PR before granting `widgets:api-keys:manage` to the production admin role) from the PR description (Shahaf Shaked, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
- 2026-12-02: PR #252 was merged into `main` with the setup steps and the deploy-order note unchanged in its description; the call with a real key or OAuth token was still listed as not yet tried (shahafa, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252)). The same day PR #253's description said the Admin role already gained three `widgets:*:manage` permissions in staging and production on 2026-12-01, which disagrees with the deploy-order advice (Nikita Turov, [veloworkai/velo#253](https://github.com/veloworkai/velo/pull/253)). Not resolved here.
