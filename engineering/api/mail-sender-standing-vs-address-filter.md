---
type: System
title: "Mail triggers: sender address is routing, standing is identity"
description: When filtering a mail trigger (Email, Gmail, Outlook received), the sender field is the From header as the sender wrote it.
tags:
  - connectors
  - email
  - security
  - triggers
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-16
sources:
  - resource: https://github.com/veloworkai/velo/pull/273
    title: veloworkai/velo#273
  - resource: https://github.com/veloworkai/velo/pull/271
    title: veloworkai/velo#271
---
When filtering a mail trigger (Email, Gmail, Outlook `received`), the **sender** field is the `From` header as the sender wrote it. It is routing, not proof of identity, so it can be forged. Use the **sender standing** fact to condition on who actually sent it.

`standing` is `colleague` only when both hold:
1. the provider authenticated the `From` domain, and
2. the org named the sender: first the mailbox's trusted senders, then WorkOS membership.

Anyone else is `external`. It is the same verdict as the prompt's `sender_standing`, so a trigger filter and the agent's prompt framing agree. The sender field's (i) in the builder says the address is routing. A bare domain on an address rule matches the domain and its subdomains.

**Gotcha: a failed WorkOS lookup reads as `external`.** When the WorkOS member lookup fails, `standing` still reads `external`, matching what the prompt tells the agent, so a rule `standing is external` passes on a failed check. This is deliberate and differs from other connectors' failed lookups, which report `UNAVAILABLE_FACT` and fail every rule (see [trigger-event-filters](/engineering/api/trigger-event-filters.md)); PR #273 (merged 2026-12-16) left mail as is.

The mailbox folder is not a filter field: it is the event's scope. See [trigger-event-filters](/engineering/api/trigger-event-filters.md) and [trigger-follows-agent-reach](/engineering/api/trigger-follows-agent-reach.md).

## Timeline
- 2026-12-14: Introduced with the trigger filters in PR #271 (open at time of writing) (nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271)).
- 2026-12-15: The trigger filters this note describes shipped when PR #271 merged into main (Nikita Turov / nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271)).
- 2026-12-15: PR #273 (open) states that mail's `standing` fact still reads `external` when the WorkOS member lookup fails, while other connectors' failed lookups now fail every rule; mail was left as is on purpose (Nikita Turov / nturov-codo-tech, [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273)).
- 2026-12-16: PR #273 merged with mail's behaviour unchanged, so the exception stands (nturov-codo-tech, [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273)).
