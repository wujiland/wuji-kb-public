---
title: Review and gates for agent-built code
summary: How code that agents build is checked before it lands - independent reviewers, review tiered by risk, checks the builder cannot move, and proof that the deployed system works, not only that the tests are green.
type: index
level: 1
audience: team
pillar: [product-engineering]
sector: any
exposure: public
updated: 2026-12-11
tags: [index, agent-operations, review-and-gates, product-engineering-work]
---

# Review and gates for agent-built code

When agents write the code, the work that matters most moves to checking it. An agent can open many
pull requests a day, each one plausible, each one green on its own tests. What decides whether that
output can be trusted is everything around it: who reviews a change and how independent they are, how
much review a change gets for what it touches, which checks the builder can and cannot change, and
whether anyone has run the whole system end to end. This topic is about that layer, whatever is being
built.

## For members; not open yet

Nothing on this topic is open yet.

## Further, by arrangement

- How to keep a reviewer independent of the agent that built the change, and how much independence each
  kind of approval needs.
- A method for measuring a model reviewer on past changes with known defects before you rely on it, and
  what such a measurement can show; at one person's size, a one-afternoon test of your own reviewer.
- How to tier review and the human gate by what a change touches, with rules that stop review rounds
  spiralling and a cadence for architecture reviews.
- Where to put the fix for a recurring mistake so the next builder cannot repeat it: architecture, types,
  lints, tests, written rules, review.
- How to design gates an agent cannot move: credentials, scanner settings, required checks and budgets;
  and the half-hour way for one person to stop their agent changing its own checks.
- Why green checks are not a working system, and what proves one: end-to-end paths, an independent
  expected-answer check, outside monitoring and a person's look at the screen.
- Why serious defects gather between tickets, and the review rules and tests that catch them.

See [what else is on offer, and how to ask](../../about/wujiland/what-else-is-on-offer.md).
