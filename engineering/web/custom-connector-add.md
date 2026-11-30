---
id: custom-connector-add
title: "Custom connector Add goes to hello@velowork.io"
tags: [connectors, frontend]
updated: 2026-11-30
sources:
  - https://github.com/veloworkai/velo/pull/247
  - https://github.com/veloworkai/velo/pull/243
---
The Connectors catalog ends with a custom-connector box. Its Add opens a `mailto:` to hello@velowork.io. This is on main: veloworkai/velo#247 took it from the unmerged #243, where it was first proposed.

Around it, the catalog is one line per connector with the coming-soon ones last, and a workspace's connections are shown as cards. Arena (a PLM) is in the catalog as coming soon.

## Timeline
- 2026-11-29: Add routed to hello@velowork.io (tomer-codo, [veloworkai/velo#243](https://github.com/veloworkai/velo/pull/243)).
- 2026-11-30: #243 was closed unmerged and the change shipped through #247: Add opens a `mailto:` to hello@velowork.io, connections became cards, and the catalog became one line per connector (shahafa, [veloworkai/velo#247](https://github.com/veloworkai/velo/pull/247)).
