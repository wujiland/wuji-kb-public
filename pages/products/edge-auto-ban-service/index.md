---
title: Edge auto-ban service
summary: "The topic for building a service that reads a site's traffic records, finds attackers by what they do, and places temporary, explained, reversible bans at the network edge, with an AI second opinion that never acts."
type: index
level: 1
audience: organisation
pillar: [it-security]
sector: any
exposure: public
updated: 2026-12-11
tags: [products, edge-auto-ban, it-security]
---

# Edge auto-ban service

An edge auto-ban service watches a company's public web and API hosts from the side: it reads the
traffic records the edge provider already keeps, finds attackers by their behaviour, and blocks them at
the edge for a fixed time, with the reason written beside each block and an undo that takes seconds.
This topic is for a team or an organisation deciding to build one, with AI agents doing the building.

## The ladder

| Level | Page | What it answers | Open to |
|---|---|---|---|

No page of this topic is open yet.

## Further, by arrangement

- **What it is for and when to build one:** who uses it, when the edge vendor's own rate limits are
  enough, what AI changes and what stays with people.
- **Its domain, parts and design decisions:** the words to keep apart, every component and why it
  exists, and the choices that make it safe to leave running.
- **The how-tos that are easy to get wrong:** bans that expire and explain themselves, rules that act
  on behaviour and spare real users, and how a security team runs it with agents without wearing out.
- **An AI second opinion that cannot act:** how to gate a classifier offline and run it in shadow.
- **The build in order, and how to tell it still works:** from a first rule in trial to a full service,
  and the quiet failures to watch for.
- **The smallest honest version:** what one person or a small team builds first.

To ask about any of these, see [What else is on offer, and how to ask](../../about/wujiland/what-else-is-on-offer.md).

## Elsewhere in this base

- [IT and security work](../../ai-transformation/it-and-security-work/index.md): what AI does for a
  security team's own work.
- [Guards of an app platform](../../platform-building/guards/index.md): what a platform enforces around
  the apps people build.
- [Scheduled jobs and unattended runs](../../agent-operations/unattended-runs/index.md)
- [A team's shared agent](../../agent-engineering/team-agent/index.md)
