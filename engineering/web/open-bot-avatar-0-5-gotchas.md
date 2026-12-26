---
type: System
title: "open-bot-avatar 0.5: imported materials, and destroy() blanks the canvas"
description: Two behaviour changes in open-bot-avatar 0.5 (the bot avatars shown in the Runs list, the agent builder and the Look detail) bit the upgrade.
tags:
  - frontend
  - gotcha
  - dependencies
  - agents
generated:
  by: process:velo-librarian
  at: 2026-12-06
sources:
  - resource: https://github.com/veloworkai/velo/pull/263
    title: veloworkai/velo#263
---
Two behaviour changes in open-bot-avatar 0.5 (the bot avatars shown in the Runs list, the agent builder and the Look detail) bit the upgrade.

- **A material is an imported value, not a string.** Pass `open-bot-avatar/materials/fluffy`; the string `'fluffy'` fails to typecheck, and at runtime it draws a flat bot with no fur.
- **`destroy()` zeroes the canvas** to free its bitmap. Copying a still from an avatar after it was destroyed ran `drawImage` on a 0×0 canvas and threw, which crashed the agent builder. `packages/frontend/app/agents/utils/stillAvatars.ts` now waits for a painted canvas and copies it before destroying the offscreen avatar. Copy first, destroy second.

## Timeline
- 2026-12-06: Upgrade to open-bot-avatar 0.5.2 merged with the imported material and the copy-before-destroy fix. The author checked the Runs list's still bots, the builder's bot and the Look detail's tiles in the browser, with no console errors (shahafa, [veloworkai/velo#263](https://github.com/veloworkai/velo/pull/263)).
