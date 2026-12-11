---
title: "Get a domain onto Cloudflare: buy, move or keep where it is"
summary: Four cases, each with steps. No domain yet, buy it at Cloudflare. Have one, either change only its nameservers or transfer it too. Want DNS elsewhere, know what that costs. Then attach the domain to your site.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://developers.cloudflare.com/registrar/
  - https://www.cloudflare.com/products/registrar/
  - https://developers.cloudflare.com/registrar/top-level-domains/
  - https://www.cloudflare.com/tld-policies/
  - https://developers.cloudflare.com/registrar/get-started/register-domain/
  - https://developers.cloudflare.com/registrar/get-started/transfer-domain-to-cloudflare/
  - https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/
  - https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
  - https://developers.cloudflare.com/workers/configuration/routing/workers-dev/
tags: [domains, dns, cloudflare, registrar, custom-domain, web-building]
---

# Get a domain onto Cloudflare: buy, move or keep where it is

If you have no domain, buy one at Cloudflare Registrar. If you already have one, the smallest change is to keep your
registrar and point the domain's nameservers at Cloudflare; moving the registration as well is optional. Once the
domain is active on Cloudflare, attach it to your site as a custom domain and the padlock comes with it.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## You need

- A Cloudflare account, signed in by you: see [The accounts you need before you build](../accounts-and-tools/the-accounts-you-need.md).
- A site already live on Cloudflare at its `workers.dev` address: see [Build a site and put it live with your assistant](../your-first-website/build-and-deploy-a-site-with-your-assistant.md).
- If you already own a domain: the sign-in to the registrar you bought it from.
- The words on [Domains and DNS in plain words](domains-and-dns-in-plain-words.md), if registrar, nameserver or MX are new to you.

## Which case are you?

| Your situation | Case | What changes |
|---|---|---|
| You have no domain yet | 1. Buy at Cloudflare | Everything starts at Cloudflare |
| You have a domain and want the least change | 2. Change only the nameservers | Your registrar stays; Cloudflare runs the directory |
| You have a domain and want one account for everything | 3. Transfer the registration | Case 2 first, then the registration moves too |
| You want your DNS to stay with another company | 4. Keep DNS elsewhere | Your own name cannot be attached to a Cloudflare site |

**Before any nameserver change: carry your email over.** If you already receive mail at your domain, its MX and TXT
records must exist at Cloudflare before the nameservers switch, or mail stops arriving. Case 2 step 2 is where this
is checked.

## Steps

### Case 1: buy a domain at Cloudflare Registrar

Choose this when you have no domain. **This costs money, every year.** A domain is paid for a year (or several) at a
time, and again at each renewal; nothing about it stays free, though your site keeps working free at its `workers.dev`
address if you never buy one. Cloudflare charges only what the registry (the body that runs the TLD) and ICANN charge,
with no markup; the price depends on the ending (`.com`, `.dev` …), and auto-renew is on by default, so the charge
recurs until you turn it off.

> Assistant: before the person buys or transfers a domain, open [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/)
> and the price shown for that exact name in their dashboard, and tell them the amount and currency for the first year,
> the renewal price, that it renews yearly by default, and that a premium name or a longer term raises it. Wait for their yes.

1. **Pick the name.** The assistant checks it is on Cloudflare's TLD list (https://www.cloudflare.com/tld-policies/;
   over 400 TLDs). Not every TLD is sold: when checked, `.hk` and `.de` were not on the list, names in non-Latin
   scripts are not supported, and `.us` has extra requirements. If yours is not there, buy it elsewhere and use case 2.
2. **You buy it yourself.** In the Cloudflare dashboard, open Register domains, search the name and choose Purchase.
   Cloudflare needs a verified email address, a payment method and contact details in plain Latin letters (ASCII). You
   can pay for up to 10 years at once for most TLDs. The assistant never sees your card details.
3. **Check:** the domain appears in your account's domain list. A domain registered at Cloudflare always uses
   Cloudflare's nameservers; you cannot point it at another DNS provider while it stays registered there.

Then go to "Attach the domain to your site" below.

### Case 2: keep your registrar, change only the nameservers

Choose this when you own a domain and want the least change. You keep paying your current registrar its yearly
renewal; Cloudflare's DNS costs nothing extra on the Free plan.

1. **Add the domain to Cloudflare.** You, or the assistant guiding you, open Domains, then Onboard a domain, and enter
   the name. Cloudflare reads the records that already exist.
2. **Compare the records before you switch.** You open your registrar's DNS page (or take a screenshot of it); the
   assistant compares it line by line with what Cloudflare found. Every MX and TXT record for your email must be
   there. Add anything missing in Cloudflare now.
3. **Turn off DNSSEC at your registrar** if it is on. DNSSEC is a signature on your directory's answers, and
   Cloudflare's instructions say to turn it off before the switch. You do this in the registrar's account.
4. **Change the nameservers.** Cloudflare shows two nameserver names. You replace the registrar's nameservers with
   exactly those two, in the registrar's account.

   *Where to find it at your registrar:* sign in, open the domain, and look for a section named DNS, Nameservers
   or Domain settings. Choose the option for custom nameservers (rather than the registrar's own), delete the
   names there and enter the two Cloudflare showed. Do this only after DNSSEC is off (step 3). Screens differ between registrars; if you cannot find it, send your assistant a screenshot of the page.
5. **Wait.** Cloudflare says to allow up to 24 hours and emails you when the domain is Active.
6. **Check:** the domain shows as Active in Cloudflare, and anything the domain already served still works; if you
   receive email there, a test message to you@yourdomain arrives.

### Case 3: transfer the registration to Cloudflare

Choose this when you want domain, DNS and site in one account and to pay registry cost on renewal. Cloudflare accepts
a transfer only when all of these hold:

- the domain was registered at least 60 days ago and has not been transferred in the last 60 days;
- the owner's name, organisation and email have not changed in the last 60 days;
- the domain has not expired, and contains only letters, digits and hyphens;
- the domain is already Active on Cloudflare's nameservers (case 2, done first).

1. **Finish case 2** and wait until the domain is Active.
2. **Unlock the domain** at your current registrar, and ask it for the authorisation code (also called the EPP code).
   You do both; the code is like a key, so you paste it into Cloudflare yourself, never into the chat.
3. **Start the transfer.** In Cloudflare, open Transfer Domains, select the domain and enter the code. Most transfers
   add one year to the registration and you pay for that year (this step costs money: the check in case 1 applies); some country domains, such as `.uk`, add no year and
   charge no fee.
4. **Approve it** at the old registrar.
5. **Wait.** Up to five business days for most domains, and up to ten for a few country domains.
6. **Check:** the domain is listed under Cloudflare Registrar. If you had DNSSEC on before, turn it back on now, in
   Cloudflare.

### Case 4: keep your DNS with another company

Choose this when your DNS must stay where it is, for example because someone else manages it. Be clear about what
follows: attaching your own name to a Cloudflare Worker (Cloudflare's name for a site it runs) needs the domain's DNS
on Cloudflare. Without it, your site still works at its `workers.dev` address, which Cloudflare describes as meant for
personal and hobby use. If your own name matters and the DNS cannot move, a host that works with DNS elsewhere is the
better choice: see [Other places to host a site](../hosting/other-places-to-host-a-site.md). How a domain is
connected to any host or site builder, in general, is in
[A site when your assistant can only chat](../your-first-website/a-site-when-your-assistant-can-only-chat.md#connect-a-domain-you-own-to-any-host-or-builder).

## Attach the domain to your site

Once the domain is Active on Cloudflare (cases 1, 2 or 3):

1. **Add the custom domain.** You, or the assistant guiding you, open the Worker, then Settings, then Domains & Routes,
   then Add, then Custom Domain, and enter the name (for example `yourname.com` or `www.yourname.com`). An assistant
   working in your repository can instead add a route marked as a custom domain to the Worker's settings file
   (`custom_domain = true` in `wrangler.toml`; the same `custom_domain` setting in `wrangler.jsonc`) and deploy.
   For both `yourname.com` and `www.yourname.com`, add each name.
2. **Cloudflare does the rest.** It creates the DNS record and issues a certificate. It refuses a name that already
   has a CNAME record (remove the old one first) and does not accept wildcards such as `*.yourname.com`.
3. **Check:** open `https://` and your domain in a private browser window. The site loads and the padlock shows.

> Say to your assistant: "My domain is active on Cloudflare. Attach it to my site as a custom domain, then check that
> it loads over https."

## You are done when

- The domain shows as Active in Cloudflare (or, for case 1, is listed in your account).
- Your site opens at your own domain with the padlock.
- If you had email at the domain, a test message still arrives.

## If it goes wrong

- **Still not Active after 24 hours.** Check that the registrar shows exactly Cloudflare's two nameservers and no
  others, and that DNSSEC is off.
- **Email stopped.** An MX or TXT record was not carried over. Copy it from your registrar's old records (or your mail
  provider's set-up page) into Cloudflare's DNS.
- **"Hostname already has a CNAME" when adding the custom domain.** Delete that record in Cloudflare's DNS, then add
  the custom domain again.
- **Transfer refused.** One of the conditions above is not met; the 60-day rules are the usual cause. Wait, and keep
  case 2 in the meantime: your site works either way.

## Related

- [Domains and DNS in plain words](domains-and-dns-in-plain-words.md)
- Email at your own domain without running a mail server (for members; not open yet)
- [Why we recommend Cloudflare for most sites](../hosting/why-we-recommend-cloudflare.md)
- [Keep passwords and tokens out of the chat](../accounts-and-tools/keep-secrets-out-of-the-chat.md)
- [Change your site safely: preview, publish, roll back](../your-first-website/change-your-site-safely.md)
