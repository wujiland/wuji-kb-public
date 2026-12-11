---
title: "Choose how to build your site: a site builder, or files your assistant writes"
summary: Three honest routes to a first website (a site builder, plain files your assistant writes and hosts on a platform such as Cloudflare, or an app framework) and a few questions that pick one.
type: concept
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://developers.cloudflare.com/pages/
  - https://developers.cloudflare.com/workers/platform/limits/
  - https://developers.cloudflare.com/workers/platform/pricing/
tags: [website, choosing, site-builder, static-site]
---

# Choose how to build your site: a site builder, or files your assistant writes

There are three sensible ways to get a first website: an all-in-one site builder, plain files your
assistant writes and puts on a hosting platform, or a full app framework from the start. For most
people with a coding assistant we recommend the second: hosting is free to start (the assistant and a domain may
cost money, as route 2 says), you own every part,
the assistant does the typing, and it can grow into an app later without starting again.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## Route 1: an all-in-one site builder

A site builder is a service where you pick a template and arrange the page by dragging blocks in
the browser. Hosting, the padlock and often the domain come bundled, for a subscription, usually charged monthly or yearly.

- **Good for:** someone who wants to see and move things with the mouse, has no assistant that can
  work on files, and is happy to pay each month for not thinking about the parts.
- **What you give up:** control. The site lives inside the builder's system; what you can change is
  what its editor offers, and moving away later usually means rebuilding.
- This base does not compare builders or their prices. Before you sign up, have your assistant read the builder's
  own pricing page with you: the amount, whether it is monthly or yearly, and what a free trial or free plan leaves out.

## Route 2: files your assistant writes, hosted on a platform (recommended)

Your assistant writes the site as ordinary files (HTML, CSS, images) in a folder on your computer,
keeps them in a private repository, and publishes them to a host such as Cloudflare. You say what
you want and look at the result; the assistant does the typing and runs the commands.

- **Good for:** most first sites (a personal page, a portfolio, a small business, an event, a
  project) when you already have, or are willing to get, an assistant that can build.
- **Cost to start:** hosting costs nothing: on Cloudflare's free plan, requests for static files are
  free and unlimited, within the limits on [What Cloudflare's free plan gives you](../hosting/what-cloudflares-free-plan-gives-you.md).
  The assistant may need a subscription ([Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md)),
  and a domain of your own, which is optional, is a yearly cost. Every cost and where to check its price now:
  [The accounts you need before you build](../accounts-and-tools/the-accounts-you-need.md).
- **What you get:** you own the files, the history and the accounts. Any assistant can pick the
  work up, because the files are plain and the history is in the repository. When you later want a
  form, a login or stored data, it is added to the same project on the same platform.
- **What it asks of you:** creating a few accounts and signing in to them yourself
  ([the accounts you need](../accounts-and-tools/the-accounts-you-need.md)), and looking at each
  change before it goes live.

Cloudflare says that new static sites and full-stack applications should start on its Workers
product, which is why the guides here use Workers rather than its Pages product. Other hosts
work the same way; see [Other places to host a site](../hosting/other-places-to-host-a-site.md).

## Route 3: an app framework from the start

A framework is a ready-made structure for building web applications: pages generated on demand,
sign-in, a database. It is more machinery to understand, check and keep up to date.

- **Good for:** a site that on day one must let people sign in, or must store and show data that
  visitors create (bookings, accounts, a shop with stock).
- **Not needed for:** a site that only tells people things. Plain files are faster, cheaper and
  harder to break.

## Questions that pick one

1. **Does the site need visitors to sign in, or to save data, on the first day?** Yes: route 3.
   No: carry on.
2. **Do you have an assistant that can read and write files and run commands on your computer?**
   ([Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md).)
   No, and you do not want one: route 1. Yes, or you are willing to get one: route 2.
3. **Do you want to own the files and be able to move host or assistant at any time?** Yes: route 2.
4. **Would you rather pay monthly than create a few accounts and approve sign-ins?** Yes: route 1.

If you are unsure, start with route 2. A plain site is the smallest thing that works; with an
assistant you already have, it costs nothing to try at a free address, and nothing in it has to be thrown away if you later need an app.

## Related

- [What a website is made of](what-a-website-is-made-of.md)
- [Build a site and put it live with your assistant](build-and-deploy-a-site-with-your-assistant.md)
- [Why we recommend Cloudflare for most sites](../hosting/why-we-recommend-cloudflare.md)
- [What Cloudflare's free plan gives you](../hosting/what-cloudflares-free-plan-gives-you.md)
- [Path: your first website](../../start/paths/your-first-website.md)
