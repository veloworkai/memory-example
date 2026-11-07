---
id: auth-sessions
title: "Auth sessions"
tags: [api, auth]
updated: 2026-10-28
---
Sessions are rows in the `sessions` table, valid for 24 hours, refreshed on use. Password reset links are single-use and expire after 24 hours (the WEB-425 fix needs this value exposed to the web app). Id migration: [[sessions-table-uuid-ids]].

## Timeline
- 2026-10-28: Reset-link expiry confirmed as 24h while debugging WEB-425 (Yossi M, #eng).
