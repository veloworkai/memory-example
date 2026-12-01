---
id: auth-session-cookie-size
title: "Sign-in session cookie must stay under 4096 bytes"
tags: [frontend, auth, gotcha, workos]
updated: 2026-12-01
sources:
  - https://github.com/veloworkai/velo/commit/0b895484c2849abe8fe5c8e726e68cb15cca10af
  - https://github.com/veloworkai/velo/pull/252
---
The web app's sign-in session cookie (`wos-session`, AuthKit's session) must stay under the browser's 4096-byte limit. WorkOS puts every role permission and feature flag into the access token, so adding a permission grows the cookie. Adding `widgets:api-keys:manage` to the admin role pushed an admin's cookie to about 4,100 bytes, and sign-in then failed at `/callback` with `Cookie length will exceed browser maximum`.

Fix, in veloworkai/velo#252 (open on 2026-12-01): the cookie holds AuthKit's sealed (already encrypted and authenticated) session as its bare value (`sessionStorage.server.ts`, exported as `AUTH_SESSION`), instead of React Router's cookie storage wrapping it again in JSON, base64 and a signature (about 1.4× per byte). This takes an admin's cookie from about 4,100 to about 2,900 bytes. If a cookie ever passes 4096 again, the storage throws and the frontend server logs why, rather than the browser silently dropping the cookie and sign-in looping through AuthKit. The remedy then is a smaller token (trim the WorkOS JWT template) or moving the session server-side.

Gotchas:
- AuthKit keeps the first storage it is given, and only `authkitLoader` and `authLoader` accept one, so both must spread `AUTH_SESSION` (the root loader and the `/callback` route do). `refreshSession`, `signOut`, `withAuth` and `switchToOrganization` read that storage and throw if neither loader has run in the process yet.
- A cookie in the old format unseals to nothing, so everyone signs in once more after the deploy.
- Deploy this before granting `widgets:api-keys:manage` in production: [[runbook-enable-platform-api]]. Related: [[platform-api]].

## Timeline
- 2026-12-01: Cookie overflow found with `widgets:api-keys:manage` and fixed by storing the bare AuthKit seal (Shahaf Shaked, [commit 0b89548](https://github.com/veloworkai/velo/commit/0b895484c2849abe8fe5c8e726e68cb15cca10af), [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
