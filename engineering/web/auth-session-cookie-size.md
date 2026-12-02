---
id: auth-session-cookie-size
title: "Sign-in session cookie must stay under 4096 bytes"
tags: [frontend, auth, gotcha, workos]
updated: 2026-12-02
sources:
  - https://github.com/veloworkai/velo/pull/253
  - https://github.com/veloworkai/velo/commit/0b895484c2849abe8fe5c8e726e68cb15cca10af
  - https://github.com/veloworkai/velo/pull/252
---
The web app's sign-in session cookie (`wos-session`, AuthKit's session) must stay under the browser's 4096-byte limit. WorkOS puts every role permission and feature flag into the access token, so adding a permission grows the cookie. Adding `widgets:api-keys:manage` to the admin role pushed an admin's cookie to about 4,100 bytes, and sign-in then failed at `/callback` with `Cookie length will exceed browser maximum` (logged as `Length: 4104`). AuthKit's default storage (`createCookieSessionStorage`) wraps the sealed session in JSON, base64 and a second signature, and throws once one `Set-Cookie` passes 4096 characters, which leaves room for a seal of only about 2975 characters. An admin with a longer user record (for example a Google sign-in with a profile-picture URL) hits it first.

Two open PRs fix it, and both store the bare seal; they overlap, and which one lands is not decided.
- **veloworkai/velo#252** (open on 2026-12-01; part of the Platform API PR): the cookie holds AuthKit's sealed (already encrypted and authenticated) session as its bare value (`sessionStorage.server.ts`, exported as `AUTH_SESSION`), instead of React Router's cookie storage wrapping it again in JSON, base64 and a signature (about 1.4× per byte). This takes an admin's cookie from about 4,100 to about 2,900 bytes. If a cookie ever passes 4096 again, the storage throws and the frontend server logs why, rather than the browser silently dropping the cookie and sign-in looping through AuthKit.
- **veloworkai/velo#253** (open on 2026-12-02; Nikita Turov): the same bare-seal idea in `app/auth/authSession.ts`, with room for about 4000 characters in one cookie, and a seal larger than that is split across `wos-session`, `wos-session.1` and `wos-session.2`, with the chunk count at the start of the first (`<n>.`). At most 3 chunks, because Node caps request headers at 16 KB; past that it throws a clear error. Chunks no longer needed are expired, and sign-out expires all of them. The cookie still grows with every permission and feature flag; a server-side session (the cookie holds only an id) would remove that, and #253 gives roughly three times the room. Optional `WORKOS_COOKIE_NAME` (default `wos-session`) lets a second local checkout keep its sign-in apart, because cookies on `localhost` ignore the port.

The remedy if a cookie still passes the limit is a smaller token (trim the WorkOS JWT template) or moving the session server-side.

Gotchas:
- AuthKit keeps the first storage it is given, and only `authkitLoader` and `authLoader` accept one, so both must pass the custom storage (the root loader and the `/callback` route do; #253 spells it `authSessionOptions()`). `refreshSession`, `signOut`, `withAuth` and `switchToOrganization` read that storage and throw if neither loader has run in the process yet. A running dev server picks a storage change up only on restart.
- With chunking (#253), AuthKit hands `commitSession`'s result on as one joined `Set-Cookie` value, so a root `middleware` in `root.tsx` (`unpackSetCookies`) splits it into one header per cookie on every response, resource routes included, and `withCookie` (onboarding) handles the packed value too.
- A cookie in the old format unseals to nothing, so everyone signs in once more after the deploy (stated in both PRs).
- Deploy this before granting `widgets:api-keys:manage` in production: [[runbook-enable-platform-api]]. Related: [[platform-api]]. (conflicting reports — see timeline: #253 says the Admin role already gained three `widgets:*:manage` permissions in staging and production on 2026-12-01.)

## Timeline
- 2026-12-01: Cookie overflow found with `widgets:api-keys:manage` and fixed by storing the bare AuthKit seal (Shahaf Shaked, [commit 0b89548](https://github.com/veloworkai/velo/commit/0b895484c2849abe8fe5c8e726e68cb15cca10af), [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
- 2026-12-02: A second, standalone fix proposed: bare seal in one cookie up to about 4000 characters, then up to 3 chunked cookies, a root middleware splitting the packed `Set-Cookie`, and `WORKOS_COOKIE_NAME`. Its description says that on 2026-12-01 the Admin role gained three `widgets:*:manage` permissions in staging and production, that production runs the same code, and that sign-in as an admin of Acme failed on main (`Length: 4104` / `4106`) and worked on the branch (Nikita Turov, [veloworkai/velo#253](https://github.com/veloworkai/velo/pull/253), PR open). It does not mention #252, and it is unknown which one will land. The deploy-order advice above (from #252) and this claim that the permissions are already in production disagree.
