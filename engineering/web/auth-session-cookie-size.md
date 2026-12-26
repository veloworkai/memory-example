---
type: System
title: Sign-in session cookie must stay under 4096 bytes
description: The web app's sign-in session cookie (wos-session, AuthKit's session) must stay under the browser's 4096-byte limit.
tags:
  - frontend
  - auth
  - gotcha
  - workos
generated:
  by: process:velo-librarian
  at: 2026-12-02
sources:
  - resource: https://github.com/veloworkai/velo/pull/253
    title: veloworkai/velo#253
  - resource: https://github.com/veloworkai/velo/commit/0b895484c2849abe8fe5c8e726e68cb15cca10af
  - resource: https://github.com/veloworkai/velo/pull/252
    title: veloworkai/velo#252
---
The web app's sign-in session cookie (`wos-session`, AuthKit's session) must stay under the browser's 4096-byte limit. WorkOS puts every role permission and feature flag into the access token, so adding a permission grows the cookie. Adding `widgets:api-keys:manage` to the admin role pushed an admin's cookie to about 4,100 bytes, and sign-in then failed at `/callback` with `Cookie length will exceed browser maximum` (logged as `Length: 4104`). AuthKit's default storage (`createCookieSessionStorage`) wraps the sealed session in JSON, base64 and a second signature, and throws once one `Set-Cookie` passes 4096 characters, which leaves room for a seal of only about 2975 characters. An admin with a longer user record (for example a Google sign-in with a profile-picture URL) hits it first.

The fix that shipped is in **veloworkai/velo#252** (merged into `main` on 2026-12-02, as part of the Platform API PR): the cookie holds AuthKit's sealed (already encrypted and authenticated) session as its bare value (`sessionStorage.server.ts`, exported as `AUTH_SESSION`), instead of React Router's cookie storage wrapping it again in JSON, base64 and a signature (about 1.4× per byte). This takes an admin's cookie from about 4,100 to about 2,900 bytes. If a cookie ever passes 4096 again, the storage throws and the frontend server logs why, rather than the browser silently dropping the cookie and sign-in looping through AuthKit. Cookies in the old format are not read, so everyone signed in once more after the deploy.

A competing fix, **veloworkai/velo#253** (Nikita Turov), was closed without merging on 2026-12-02, minutes after #252 merged; no reason was recorded. It was not shipped. It used the same bare-seal idea in `app/auth/authSession.ts`, with room for about 4000 characters in one cookie, and split a larger seal across `wos-session`, `wos-session.1` and `wos-session.2` (chunk count at the start of the first; at most 3 chunks, because Node caps request headers at 16 KB). It also proposed an optional `WORKOS_COOKIE_NAME` so a second local checkout keeps its sign-in apart, because cookies on `localhost` ignore the port. Nothing in this paragraph is in `main`.

The cookie still grows with every permission and feature flag. The remedy if it passes the limit again is a smaller token (trim the WorkOS JWT template) or moving the session server-side (the cookie holds only an id), which #253's description named as the way to remove the limit entirely.

Gotchas:
- AuthKit keeps the first storage it is given, and only `authkitLoader` and `authLoader` accept one, so both must pass the custom storage (the root loader and the `/callback` route do; #253 spelled it `authSessionOptions()`). `refreshSession`, `signOut`, `withAuth` and `switchToOrganization` read that storage and throw if neither loader has run in the process yet. A running dev server picks a storage change up only on restart.
- Cookies on `localhost` ignore the port, so two local checkouts share one sign-in cookie (stated in #253).
- Deploy order: #252 asked for it to be deployed before granting `widgets:api-keys:manage` in production: [runbook-enable-platform-api](/ops/runbook-enable-platform-api.md). Related: [platform-api](/engineering/api/platform-api.md). (conflicting reports — see timeline: #253 says the Admin role already gained three `widgets:*:manage` permissions in staging and production on 2026-12-01.)

## Timeline
- 2026-12-01: Cookie overflow found with `widgets:api-keys:manage` and fixed by storing the bare AuthKit seal (Shahaf Shaked, [commit 0b89548](https://github.com/veloworkai/velo/commit/0b895484c2849abe8fe5c8e726e68cb15cca10af), [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
- 2026-12-02: A second, standalone fix proposed: bare seal in one cookie up to about 4000 characters, then up to 3 chunked cookies, a root middleware splitting the packed `Set-Cookie`, and `WORKOS_COOKIE_NAME`. Its description says that on 2026-12-01 the Admin role gained three `widgets:*:manage` permissions in staging and production, that production runs the same code, and that sign-in as an admin of Acme failed on main (`Length: 4104` / `4106`) and worked on the branch (Nikita Turov, [veloworkai/velo#253](https://github.com/veloworkai/velo/pull/253), PR open). It does not mention #252, and it is unknown which one will land. The deploy-order advice above (from #252) and this claim that the permissions are already in production disagree.
- 2026-12-02: PR #252 was merged into `main` with the bare-seal cookie fix (shahafa, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252)). PR #253 was closed without merging the same day; the reason was not stated (nturov-codo-tech, [veloworkai/velo#253](https://github.com/veloworkai/velo/pull/253)). The disagreement about whether the Admin role already held the `widgets:*:manage` permissions in production is still unresolved: nothing in these events says which environments had them when #252 merged.
