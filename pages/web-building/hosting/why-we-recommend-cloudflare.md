---
title: Why we recommend Cloudflare for most sites
summary: "Cloudflare is what we use and recommend for a first site: free to start, domain, DNS, padlock, hosting and protection in one account, room to grow into an app, and made to be driven by an assistant. The honest costs, and when another host is better."
type: concept
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://developers.cloudflare.com/pages/
  - https://developers.cloudflare.com/workers/platform/pricing/
  - https://developers.cloudflare.com/workers/platform/limits/
  - https://developers.cloudflare.com/registrar/
  - https://developers.cloudflare.com/registrar/top-level-domains/
  - https://developers.cloudflare.com/registrar/get-started/register-domain/
  - https://www.cloudflare.com/plans/
  - https://www.cloudflare.com/plans/sase-zero-trust.md
  - https://developers.cloudflare.com/web-analytics/
  - https://developers.cloudflare.com/r2/pricing/
  - https://developers.cloudflare.com/kv/platform/pricing/
  - https://developers.cloudflare.com/d1/platform/pricing/
  - https://developers.cloudflare.com/agents/model-context-protocol/mcp-servers-for-cloudflare/
  - https://developers.cloudflare.com/llms.txt
  - https://developers.cloudflare.com/agent-setup/
  - https://developers.cloudflare.com/workers/static-assets/get-started/
tags: [hosting, cloudflare, recommendation, web-building]
---

# Why we recommend Cloudflare for most sites

We recommend Cloudflare for most first sites because one account, free to start, covers everything a site needs (the domain, its
directory, the padlock, the hosting and protection; at Cloudflare only the domain costs money, yearly, until a site outgrows the free limits) and the same account grows with you into an app. It is also made
to be driven by an assistant, which matters when the assistant does the typing. It is what we use; the choice stays
yours, and the routes we would pick instead in some cases are named below.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## The reasons

Each reason can be checked against Cloudflare's own documents, listed under sources.

1. **Free to start, with generous limits.** A site on Cloudflare Workers (Cloudflare's service for running sites and
   apps, and the one Cloudflare itself says to start new static sites on) costs nothing on the Free plan. Requests for
   a site's files (pages, images, styles), which Cloudflare calls static assets, are free and unlimited, and the Free
   plan also includes 100,000 Worker requests a day. The numbers are on [What Cloudflare's free plan gives you](what-cloudflares-free-plan-gives-you.md).
2. **Everything in one account.** Cloudflare sells domains, runs DNS, issues the certificate behind the padlock, hosts
   the site, includes protection against floods of traffic (DDoS protection) and offers Web Analytics, a visitor count,
   on every plan. One sign-in, one place to look when something breaks.
3. **Domains at cost.** A domain is a yearly charge. Cloudflare Registrar charges only what the registry and ICANN
   charge, with no markup, and renews automatically by default, so the charge recurs until you turn renewal off. See [Get a domain onto Cloudflare](../domains-and-dns/get-a-domain-onto-cloudflare.md).
4. **The same platform grows with you.** A static page today can become an app tomorrow without moving: file storage
   (R2), a simple key-and-value store (KV) and a database (D1) each have a free allowance, and Cloudflare Access can put
   a sign-in gate in front of a site, free for up to 50 users.
5. **Built to be driven by an assistant.** Wrangler, Cloudflare's command-line tool, creates and deploys a site with a
   few commands an assistant can type. Every product's documentation has an index written for assistants (an
   `llms.txt` file). Cloudflare runs MCP servers (connectors that let an assistant read its documentation and act
   through its API), and publishes a skills plugin for Claude Code, with set-up guides for Codex, Cursor, Copilot,
   OpenCode and others.
6. **A worldwide network by default.** The Free plan includes Cloudflare's content delivery network: your site is
   served from Cloudflare's network, not from one computer in one place, with nothing to set up.

## The honest costs

- **Money, at two points.** A domain is charged yearly; the paid Workers plan is charged monthly, and only if a site
  outgrows the free limits. The assistant that builds the site is a separate cost of its own
  ([Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md)). Where each price
  is checked before paying: [The accounts you need before you build](../accounts-and-tools/the-accounts-you-need.md).
- **One more account to learn.** Cloudflare's dashboard is large, because it serves companies of every size. Your
  assistant can find its way around it, but you still sign in, approve and pay there yourself.
- **A domain bought there stays on its nameservers.** A domain registered at Cloudflare must use Cloudflare's DNS; you
  cannot point it at another DNS provider while it stays registered there.
- **Not every TLD is sold.** Over 400 are, but some country domains are not (`.hk` and `.de` were not on the list when
  checked), nor are names in non-Latin scripts.
- **Workers is not the right tool for everything.** A large existing WordPress site, or an app that needs a server
  running all the time, belongs on a host built for that.
- **Everything with one company.** Some people prefer not to keep domain, DNS and site in one place, so that one
  account problem cannot take all three down. That is a fair choice; case 2 on
  [Get a domain onto Cloudflare](../domains-and-dns/get-a-domain-onto-cloudflare.md) keeps the domain at your registrar.

## When another route is the better choice

- You want to design by dragging boxes and never see a file: an all-in-one site builder.
- Your site is built with a framework whose makers run their own host, and you want their defaults.
- Your project is public, small and non-commercial, and you want it next to its code on GitHub.
- Your DNS must stay with another company and your own name matters.

Each of these is on [Other places to host a site](other-places-to-host-a-site.md). Whichever you choose, the rest of
this base (the repository, the design, the checking) carries over.

## Related

- [What Cloudflare's free plan gives you](what-cloudflares-free-plan-gives-you.md)
- [Other places to host a site](other-places-to-host-a-site.md)
- [Get a domain onto Cloudflare: buy, move or keep where it is](../domains-and-dns/get-a-domain-onto-cloudflare.md)
- [Choose how to build your site: a site builder, or files your assistant writes](../your-first-website/choose-how-to-build-your-site.md)
- [Build a site and put it live with your assistant](../your-first-website/build-and-deploy-a-site-with-your-assistant.md)
