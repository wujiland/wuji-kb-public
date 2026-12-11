---
title: Guards of an app platform
summary: "The guards a platform puts around apps that people outside engineering build: what each one stops, what it costs, and how to tell it is working."
type: index
level: 1
audience: organisation
pillar: [it-security, control]
sector: any
exposure: public
updated: 2026-12-09
tags: [platform-building, guards, security]
---

# Guards of an app platform

When many people build small apps on one platform, safety cannot depend on each builder remembering
every rule. It depends on guards: rules the platform enforces whatever the builder does. A sign-in gate
in front of every app, no credential in a builder's hands, every opening declared and reviewed, nothing
deleted on a document's word. This topic takes the guards one at a time: what each stops, what it costs
in money, friction and an operator's time, and how you tell it works.

A single builder needs less than this. The pages on
[Access and release](../access-and-release/index.md) and
[Small apps on Cloudflare](../small-apps-on-cloudflare/index.md) cover one person's set-up.

## The ladder

| Level | Page | What it answers | Open to |
|---|---|---|---|

No page of this topic is open yet.

## Further, by arrangement

- **A catalogue of guards with a verdict on each:** what it stops, what it costs, what the record shows,
  and whether we would keep it, so a security lead can choose what to copy first.
- **The gate in front of every app:** sign-in and device checks by default, what they cost, and the
  devices that can never pass them.
- **Openings and outbound routes:** how to let in webhooks, tool servers and public pages, and let apps
  reach private networks, without leaving holes nobody owns.
- **Retiring apps at scale, and rules for every repository:** the steps that stop retired apps leaving
  doors open, and repository protection written once as code.
- **A case:** the guards a platform gains, incident by incident, and what that teaches
  about putting them in first.

To ask about any of these, see [What else is on offer, and how to ask](../../about/wujiland/what-else-is-on-offer.md).
