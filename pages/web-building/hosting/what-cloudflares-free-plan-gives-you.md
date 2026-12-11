---
title: What Cloudflare's free plan gives you
summary: The free limits a small site on Cloudflare meets (requests, files, builds, storage, a sign-in gate) as Cloudflare stated them on 2026-12-04, what happens at a limit, and the price of the paid Workers plan.
type: reference
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://developers.cloudflare.com/workers/platform/limits/
  - https://developers.cloudflare.com/workers/platform/pricing/
  - https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/
  - https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/
  - https://developers.cloudflare.com/r2/pricing/
  - https://developers.cloudflare.com/kv/platform/pricing/
  - https://developers.cloudflare.com/d1/platform/pricing/
  - https://www.cloudflare.com/plans/
  - https://www.cloudflare.com/plans/sase-zero-trust.md
  - https://developers.cloudflare.com/web-analytics/
tags: [hosting, cloudflare, pricing, limits, reference]
---

# What Cloudflare's free plan gives you

A small site on Cloudflare runs on the Free plan at no cost: its files are served free and without limit, and the
allowances for code, builds, storage and a sign-in gate are well above what a personal site uses. Two things cost
money: a domain, charged yearly, and the paid Workers plan, charged monthly, which starts at US$5 a month (as read on
Cloudflare's pricing page on 2026-12-04) and is needed only when you outgrow the free limits below.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

Limits and prices change. This page records them as Cloudflare stated them on 2026-12-04; before a decision that
depends on a number, have your assistant read the page listed under sources for that row.

## Hosting a site (Workers)

Workers is Cloudflare's service for running sites and apps. A static site is a Worker that only serves files.

| What a small site uses | Free limit |
|---|---|
| Requests for the site's files (pages, images, styles: "static assets") | Free and unlimited |
| Requests that run Worker code | 100,000 a day |
| Computer time per request of Worker code | 10 milliseconds |
| Workers per account | 100 |
| Files in one version of a site | 20,000 |
| Size of one file | 25 MiB |
| Earlier versions kept for rolling back | The last 100 (versions older than 30 days may be deleted) |

**At the daily limit:** further requests to Worker code fail with Error 1027 until the count resets at 00:00 UTC.

## Building from GitHub (Workers Builds)

| What a small site uses | Free limit |
|---|---|
| Build minutes | 3,000 a month |
| Builds at the same time | 1 |

How to connect it: [Connect GitHub so every change deploys itself](connect-github-so-every-change-deploys.md).

## Storing data, when a site becomes an app

| Service | What it is | Free limit |
|---|---|---|
| R2 | File storage | 10 GB stored a month; 1 million Class A and 10 million Class B operations a month (Cloudflare's two kinds of request to storage); no charge for data going out |
| KV | A simple store of keys and values | 100,000 reads and 1,000 writes a day; 1 GB stored |
| D1 | A database | 5 million rows read and 100,000 rows written a day; 5 GB stored; 10 databases |

Past these allowances, storage and requests are charged by use, monthly, on the paid plan; the free allowance stays.
This step can cost money: the instruction to check the price is under the paid Workers plan below.

## Included on the Free plan, without a number to watch

Cloudflare's plans page lists these as part of the Free plan:

- **DNS**, the directory for your domain: see [Domains and DNS in plain words](../domains-and-dns/domains-and-dns-in-plain-words.md).
- **The certificate behind the padlock** (Cloudflare calls it Universal SSL).
- **CDN**, its content delivery network, and **DDoS protection** against floods of traffic.
- **Web Analytics**, a visitor count, available on all plans.
- **Email Routing**, forwarding mail at your domain: see Email at your own domain without running a mail server (for members; not open yet).
- **Turnstile**, an alternative to a CAPTCHA (the check that a visitor is a person).

## A sign-in gate (Cloudflare Access)

Cloudflare Access, part of its Zero Trust products, has a Free plan at $0 for up to 50 users (as read on Cloudflare's
plans page on 2026-12-04). More users than that are paid, per user, monthly. See
Put a page behind a login (for members; not open yet).

## Domains

Domains are not free: a domain is charged yearly, and again at every renewal. Cloudflare Registrar charges only what
the registry and ICANN charge, with no markup, and the price depends on the name's ending. See
[Get a domain onto Cloudflare: buy, move or keep where it is](../domains-and-dns/get-a-domain-onto-cloudflare.md).

## The paid Workers plan

| | Workers Paid |
|---|---|
| Price | US$5 a month minimum |
| Requests included | 10 million a month |
| Beyond that | US$0.30 per million requests |
| Build minutes | 6,000 a month, 6 builds at the same time, then US$0.005 a minute |

These figures are as read on Cloudflare's pricing pages on 2026-12-04. The plan is charged monthly and recurs until you
cancel it; use beyond what it includes is added to the bill.

A site that only serves files does not need it, since those requests are free and unlimited. The reason to move
would be an app whose code runs on more than 100,000 requests a day.

> Assistant: before the person moves to Workers Paid or uses storage past the free allowance, open
> [Cloudflare's Workers pricing page](https://developers.cloudflare.com/workers/platform/pricing/) (and, for the other
> products, [Cloudflare's plans page](https://www.cloudflare.com/plans/)) and tell them the current amount and currency,
> that it recurs monthly, what stays free, and what use would raise the bill. Wait for their yes.

## Related

- [Why we recommend Cloudflare for most sites](why-we-recommend-cloudflare.md)
- [Other places to host a site](other-places-to-host-a-site.md)
- [Connect GitHub so every change deploys itself](connect-github-so-every-change-deploys.md)
- What to add after launch: forms, visitor counts, a login (for members; not open yet)
- [The accounts you need before you build](../accounts-and-tools/the-accounts-you-need.md)
