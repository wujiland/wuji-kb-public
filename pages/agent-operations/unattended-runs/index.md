---
title: Running agents unattended
summary: How to leave agents working while you are away - what to check before you leave, how a run paces itself against usage limits, how it stops without cutting work, and how it picks up again.
type: index
level: 1
audience: personal
pillar: [product-engineering]
sector: any
exposure: public
updated: 2026-12-10
tags: [index, agent-operations, loops]
---

# Running agents unattended

Leaving agents to work while you sleep or travel is where most of the gain of running many agents comes
from, and where most of the waste hides. A run left alone needs to know when to stop, how to stop without
losing work, how to pace itself against the limits of the accounts it runs on, and how to start again by
itself. This topic is about those rules, for one person's runs first.

## For members; not open yet

Nothing on this topic is open yet.

## Further, by arrangement

- What to check before you leave builders alone: that they have enough ready work, that they are contained,
  and that they will stop.
- How to stop a run gracefully, and how to keep runs inside an assistant account's usage limits with room for the work still running.
- How a paused run resumes on its own, and how a fresh session continues from one written prompt.
- Patterns for scheduled jobs that never pass off a failure as success.

See [what else is on offer, and how to ask](../../about/wujiland/what-else-is-on-offer.md).
