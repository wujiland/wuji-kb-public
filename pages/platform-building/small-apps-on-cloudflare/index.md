---
title: Small apps on Cloudflare
summary: Going from a website to a small working app on your own Cloudflare and GitHub accounts, built with a coding agent. What this topic covers and what is available on request.
type: index
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-08
tags: [cloudflare, apps, agents]
---

# Small apps on Cloudflare

A small app is a website with a script behind it: it stores something, reacts to a request, or runs on a
schedule. With a coding agent doing the typing, one person can build and run such apps on their own
Cloudflare and GitHub accounts. What makes the difference is less the code than the habits around it:
deciding what kind of app it is before building, keeping keys out of the code, testing the live app rather
than trusting a green build, and knowing how to switch an app off without losing anything.

If you have not yet put a site live, start with
[Build a site and put it live with your assistant](../../web-building/your-first-website/build-and-deploy-a-site-with-your-assistant.md);
everything here builds on it.

## The ladder

| Level | Page | What it answers | Open to |
|---|---|---|---|
| 2 | Build and ship a small app on Cloudflare with an agent (for members; not open yet) | The route from idea to a gated, live app, with the process scaled to the stakes | members (not open yet) |
| 2 | Secrets for small apps: names in the repository, values in one store (for members; not open yet) | Where secret names and values live, and the two traps where a secret quietly goes empty | members (not open yet) |
| 2 | Retire an app safely (for members; not open yet) | Switch off first, delete later after a checked archive, revoke outside keys | members (not open yet) |
| 2 | A script that calls an app behind Cloudflare needs its own User-Agent (for members; not open yet) | Why the edge refuses a script with error 1010, and the one real call that shows it | members (not open yet) |

Pages marked "members (not open yet)" will open to people who sign up; sign-up is not open yet.

## Further, by arrangement

- Choosing where an app keeps its data on Cloudflare, with the limits and recovery traps to know first.
- The failures that give no error: in CI, on the runtime, and when calling someone else's API, with the
  checks that catch them, and how to let an agent test the live app behind its login.
- Rules and guards for code that holds or moves money, and where those guards stop.

[What else is on offer, and how to ask](../../about/wujiland/what-else-is-on-offer.md)
