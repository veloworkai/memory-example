---
type: System
title: "Frontend: shared providers and hooks live in shared/hooks"
description: In packages/frontend, the app-wide providers and their hooks live under app/shared/hooks/, not as loose files in app/shared/.
tags:
  - frontend
  - convention
  - imports
generated:
  by: process:velo-librarian
  at: 2026-12-21
sources:
  - resource: https://github.com/veloworkai/velo/commit/910bbc46b7ab8e888e7e792464af6a54f88775ca
  - resource: https://github.com/veloworkai/velo/pull/301
    title: veloworkai/velo#301
---
In `packages/frontend`, the app-wide providers and their hooks live under `app/shared/hooks/`, not as loose files in `app/shared/`. Import them from there:
- `@/shared/hooks/usePermissions` — `PermissionsProvider`, `useCan`, `usePermissions`, `RequirePermission`, `ALL_PERMISSIONS`
- `@/shared/hooks/useFeatureFlags` — `FeatureFlagsProvider`, `useFeatureFlag`, `FEATURE_FLAGS`
- `@/shared/hooks/useSignedInPerson` — `SignedInPersonProvider`, `useSignedInPerson`

The old paths (`@/shared/permissions`, `@/shared/featureFlags`, `@/shared/signedInPerson`) no longer exist. `packages/frontend/CLAUDE.md` points to `shared/hooks/usePermissions.tsx`.

## Timeline
- 2026-12-21: The renames came as a follow-up commit on PR #301, "Keep shared's providers in shared/hooks" (head moved from 33825e1 to 910bbc4), and merged with it (Nikita Turov, [commit 910bbc4](https://github.com/veloworkai/velo/commit/910bbc46b7ab8e888e7e792464af6a54f88775ca), [veloworkai/velo#301](https://github.com/veloworkai/velo/pull/301)).
