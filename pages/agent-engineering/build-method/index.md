---
title: A build method for work done with agents
summary: How to build anything with an AI assistant so that it is the right thing, works, and can be changed safely, from a short interview before the build to a proven switch-over at the end.
type: index
level: 1
audience: personal
pillar: [product-engineering]
sector: any
exposure: public
updated: 2026-12-08
tags: [build-method]
---

# A build method for work done with agents

An assistant can write code faster than anyone can decide what the code should do, so the risk moves
from "can we build it?" to "are we building the right thing, and will we notice when it breaks?" This
topic is about a method for that: think, specify, build, check and ship, every time, with the amount of
process scaled to what is at stake. It works for one person building with their own assistant, and it
scales to teams and organisations where many people build at once.

## The ladder

| Level | Page | What it answers | Open to |
|---|---|---|---|
| 1 | Be interviewed before you build (for members; not open yet) | How to get the idea clear before any code | public |
| 1 | Decision records that never rewrite history (for members; not open yet) | How to keep settled questions settled | public |
| 1 | [Which changes go straight to the main branch](which-changes-go-straight-to-main.md) | Which changes need a pull request and a review, and which do not | public |
| 2 | Keep confidential data out of pull requests and issues (for members; not open yet) | How to report a bug without leaking the data that proved it | public |
| 2 | Parallel briefs that claim the same next number (for members; not open yet) | How to stop specs written at the same time from colliding | public |

Pages marked "members (not open yet)" will open to people who sign up; sign-up is not open yet.

## Further, by arrangement

- A standing five-stage build method with roles, the discipline at each stage, and a simple way to
  decide how much process a change needs.
- How to make a spec earn its keep: testing the one assumption a design rests on before building on it,
  and writing tasks that check themselves.
- How to switch from a live version to a new one without surprises: isolated builds, a promotion
  checklist and a rehearsed way back.
- How an agent in daily use can feed your list of improvements, and why its requests need checking
  before you act on them.
- For organisations: how to steer many builders towards reusing what exists instead of each connecting
  to the same systems their own way.

See [What else is on offer, and how to ask](../../about/wujiland/what-else-is-on-offer.md).
