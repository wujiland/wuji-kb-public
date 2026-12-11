---
title: Domains and DNS in plain words
summary: A domain is a name you rent by the year; DNS is the public directory that says where it points. The words you will meet, the three jobs behind a working domain, and how long changes take.
type: concept
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/
  - https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
  - https://www.cloudflare.com/plans/
tags: [domains, dns, nameservers, certificates, web-building]
---

# Domains and DNS in plain words

A domain (such as `yourname.com`) is a name you rent by the year from a company called a registrar. DNS, the Domain
Name System, is the public directory that tells every browser in the world where that name points. To have a site at
your own name you need both: the name, and a directory entry that points it at your site.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## The words, one at a time

- **Domain.** The name itself. You never own it outright: you rent it, usually a year at a time, and renew it. If the
  rent lapses, the name can be lost. The rent is a yearly cost; what it is now, and the check to make before paying,
  are on [Get a domain onto Cloudflare](get-a-domain-onto-cloudflare.md).
- **TLD (top-level domain).** The last part of the name: `.com`, `.org`, `.dev`, `.co.uk`. Prices and rules differ
  by TLD, and not every registrar sells every one.
- **Registrar.** The company you rent the name from. It keeps your name, your contact details and the renewal date.
- **DNS.** The directory. For each name it holds a short list of entries, called records, that say where things go:
  the website to one place, the email to another.
- **Nameservers.** The servers that hold the directory for your name. Whichever company's nameservers are set on your
  domain runs your directory. Changing nameservers is how you hand the directory to another company.
- **DNS provider.** The company whose nameservers you use. It can be the registrar, or someone else.
- **Host.** The company whose computers serve your site's pages when someone visits.

## The common records, one line each

| Record | What it does |
|---|---|
| A / AAAA | Points a name at a computer's address on the internet (A for the older address format, AAAA for the newer one). |
| CNAME | Points a name at another name, so it goes wherever that one goes. |
| MX | Says which server receives email for the name. Without the right MX records, mail to you@yourdomain does not arrive. |
| TXT | Holds a line of text. Used to prove you own the name and to tell other mail servers which senders are genuine. |

You rarely type these by hand. The host or the DNS provider usually creates the ones it needs, and your assistant can
read them out to you.

## Three jobs, one company or three

A working domain needs three jobs done:

1. **Registrar:** rents you the name.
2. **DNS provider:** runs the directory that says where the name points.
3. **Host:** serves the site the name points to.

One company can do all three, or three companies can do one each. Neither is wrong. One company means one account and
one bill; separate companies means more places to look when something breaks. The route we recommend puts all three
with Cloudflare, for the reasons in [Why we recommend Cloudflare for most sites](../hosting/why-we-recommend-cloudflare.md);
[Get a domain onto Cloudflare](get-a-domain-onto-cloudflare.md) covers keeping your registrar or your DNS where they are.

## How long changes take

- **A record changed inside the same DNS provider** usually takes effect within minutes, though some visitors may see
  the old answer for a while because computers remember answers for a time.
- **Changing nameservers** (handing the directory to another company) takes longer. Cloudflare's own instructions say
  to allow up to 24 hours, and it sends an email when your domain is active.
- **Moving the registration** to another registrar takes days, not hours; the steps are on
  [Get a domain onto Cloudflare](get-a-domain-onto-cloudflare.md).

The practical rule: make a DNS change when you are not in a hurry, and check it worked before you tell anyone.

## The padlock

The padlock in the browser's address bar means the connection is encrypted with a certificate: a small file that
proves the site is the one it claims to be. Without one, browsers warn visitors away. On the route we recommend you do
not buy or install a certificate yourself: Cloudflare's Free plan includes one, and when you attach your domain to a
Worker (Cloudflare's name for a site or app it runs) a certificate is issued automatically.

## Related

- [Get a domain onto Cloudflare: buy, move or keep where it is](get-a-domain-onto-cloudflare.md)
- Email at your own domain without running a mail server (for members; not open yet)
- [What a website is made of](../your-first-website/what-a-website-is-made-of.md)
- [Why we recommend Cloudflare for most sites](../hosting/why-we-recommend-cloudflare.md)
- [Other places to host a site](../hosting/other-places-to-host-a-site.md)
