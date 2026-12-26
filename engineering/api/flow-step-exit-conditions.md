---
type: System
title: A step's only exit takes no condition
description: In an agent's flow graph, a step with a single exit takes that exit as soon as the step's turn ends.
tags:
  - flows
  - agents
  - convention
  - gotcha
  - demo-seed
generated:
  by: process:velo-librarian
  at: 2026-12-01
sources:
  - resource: https://github.com/veloworkai/velo/pull/251
    title: veloworkai/velo#251
---
In an agent's flow graph, a step with a single exit takes that exit as soon as the step's turn ends. Putting a condition on it does not gate the exit, it makes the run **wait** instead. Conditions belong only on the exits of a branching step (more than one exit). The API schema and the flow builder ask for conditions only there, and the demo seed follows it: its single-exit edges (for example plan→implement, implement→open-pr, review→summarize, file→notify, file-issue→reply) carry an empty condition.

## Timeline
- 2026-12-01: Demo-seed flows stripped the conditions from every single-exit edge, since a condition there made runs wait; the API schema and builder ask for conditions only on a branching step's exits (shahafa, [veloworkai/velo#251](https://github.com/veloworkai/velo/pull/251), merged 2026-12-01).
