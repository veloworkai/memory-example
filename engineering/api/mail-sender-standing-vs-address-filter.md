---
id: mail-sender-standing-vs-address-filter
title: "Mail triggers: sender address is routing, standing is identity"
tags: [connectors, email, security, triggers, gotcha]
updated: 2026-12-15
sources:
  - https://github.com/veloworkai/velo/pull/271
---
When filtering a mail trigger (Email, Gmail, Outlook `received`), the **sender** field is the `From` header as the sender wrote it. It is routing, not proof of identity, so it can be forged. Use the **sender standing** fact to condition on who actually sent it.

`standing` is `colleague` only when both hold:
1. the provider authenticated the `From` domain, and
2. the org named the sender: first the mailbox's trusted senders, then WorkOS membership.

Anyone else is `external`. It is the same verdict as the prompt's `sender_standing`, so a trigger filter and the agent's prompt framing agree. The sender field's (i) in the builder says the address is routing. A bare domain on an address rule matches the domain and its subdomains.

The mailbox folder is not a filter field: it is the event's scope. See [[trigger-event-filters]] and [[trigger-follows-agent-reach]].

## Timeline
- 2026-12-14: Introduced with the trigger filters in PR #271 (open at time of writing) (nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271)).
- 2026-12-15: The trigger filters this note describes shipped when PR #271 merged into main (Nikita Turov / nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271)).
