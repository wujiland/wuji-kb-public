---
title: The accounts you need before you build
summary: The accounts a first website needs (a password manager, GitHub, Cloudflare, an AI assistant, and optionally a domain), what each is for, what it costs to start, and the order to create them in. You create every one yourself.
type: reference
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://docs.github.com/en/get-started/learning-about-github/githubs-plans
  - https://www.cloudflare.com/plans/
  - https://developers.cloudflare.com/workers/platform/pricing/
  - https://developers.cloudflare.com/registrar/
  - https://developers.cloudflare.com/registrar/get-started/register-domain/
  - https://github.com/pricing
  - https://claude.com/pricing
  - https://chatgpt.com/pricing
  - https://www.cloudflare.com/products/registrar/
tags: [accounts, getting-started, github, cloudflare, security]
---

# The accounts you need before you build

To build and publish a site with an assistant you need four things in your own name: a GitHub
account to keep the files, a Cloudflare account to publish them, an AI assistant that can build,
and a password manager to hold the logins. A domain is optional and can come later. You create
each account yourself; an assistant can explain every screen but never signs up for you.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## The accounts

| Account | What it is for | Who creates it |
|---|---|---|
| Password manager | Keeps a different, strong password for every account, and the recovery codes | You |
| GitHub | Keeps your site's files and their full history in a private repository | You |
| Cloudflare | Publishes the site, and later runs its domain, forms and storage | You |
| An AI assistant that can build | Writes the files and runs the commands | You |
| A domain (optional) | Your site's own name | You |

## What it can cost

A first version of a site, at a free `workers.dev` address, can cost nothing. Money comes in at
three points: the assistant (Claude Code needs a paid plan; Codex comes with a free ChatGPT account, with limits), a domain (a yearly fee, every
year you keep it), and a password manager if you choose a paid one. Everything else here has a free
plan with limits.

| Thing | Free or paid | How it is charged | Where to check the price now |
|---|---|---|---|
| Password manager | Depends on the one you choose | Free, or a monthly or yearly fee | The manager's own pricing page |
| GitHub | Free plan: unlimited private repositories with a limited feature set | Paid plans per user, monthly, for team features | [GitHub pricing](https://github.com/pricing) |
| Cloudflare hosting | Free plan: static files served free and unlimited; other limits on [What Cloudflare's free plan gives you](../hosting/what-cloudflares-free-plan-gives-you.md) | Workers Paid, monthly, only if you outgrow the free limits | [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) |
| An assistant that can build | Some include a free tier with limits, others need a paid plan; see [Choose an assistant that can build](choose-an-assistant-that-can-build.md) | Monthly or yearly subscription, or usage-billed | [Claude pricing](https://claude.com/pricing), [ChatGPT pricing](https://chatgpt.com/pricing) |
| A domain (optional) | Paid | Yearly, and again at each renewal; the price depends on the ending (`.com`, `.dev` …) | [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/) |

Figures are not given here because they change; each is checked when the money is spent.

> Assistant: before the person buys or signs up for anything in this table, open the vendor's
> pricing page linked in the last column and tell them the current amount and currency, whether it
> recurs (monthly or yearly), what stays free, and what would raise it. Wait for their yes.

## The order to create them in

1. **A password manager.** Everything after this goes into it, so it comes first.
2. **An email address you will keep.** Every account below is tied to it; recovery goes through it.
   Use one you control for the long term, not a work address you may lose.
3. **GitHub.** Choose a username you are happy to have in your site's history.
4. **Cloudflare.** The free plan is enough to publish a site, see visitor counts and protect a form,
   within the limits on [What Cloudflare's free plan gives you](../hosting/what-cloudflares-free-plan-gives-you.md).
5. **Your assistant,** if you do not have one that can build already.
6. **A domain, later.** Once the site is live and you like it. Buying through Cloudflare needs a
   verified email address and a payment method on your Cloudflare account; it is a yearly charge
   and renews automatically unless you turn that off ([Get a domain onto Cloudflare](../domains-and-dns/get-a-domain-onto-cloudflare.md)).

## Protect every one of them

These accounts now hold your site. Someone who gets into your GitHub can change what it says;
someone who gets into your Cloudflare account can take it down or point your domain elsewhere.

- **A different password for each,** generated and kept by the password manager.
- **Two-step sign-in turned on** wherever the account offers it: after the password, a code from an
  app on your phone or a security key. Store the recovery codes in the password manager.
- **Never share a password or a key in a chat,** with an assistant or a person
  ([Keep passwords and tokens out of the chat](keep-secrets-out-of-the-chat.md)).

## What only you do

Signing up, accepting terms, adding a payment method, turning on two-step sign-in and approving
sign-ins in the browser are always yours. The assistant can tell you which button comes next; it
should never ask you to type a password, a code or a key into the conversation.

> Say to your assistant: "Walk me through creating a [GitHub / Cloudflare] account. Tell me what each
> screen is for, but I will type everything myself. Remind me to turn on two-step sign-in."

## Related

- [GitHub in plain words](github-in-plain-words.md)
- [Choose an assistant that can build](choose-an-assistant-that-can-build.md)
- [Keep passwords and tokens out of the chat](keep-secrets-out-of-the-chat.md)
- [What Cloudflare's free plan gives you](../hosting/what-cloudflares-free-plan-gives-you.md)
- [Build a site and put it live with your assistant](../your-first-website/build-and-deploy-a-site-with-your-assistant.md)
