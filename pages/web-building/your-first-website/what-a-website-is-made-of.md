---
title: What a website is made of
summary: The parts of a website in plain words (files, repository, host, domain, DNS, certificate, CDN, deploy, preview and production) and who provides each in the route this base recommends.
type: concept
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://developers.cloudflare.com/workers/static-assets/get-started/
  - https://developers.cloudflare.com/workers/configuration/routing/workers-dev/
  - https://developers.cloudflare.com/workers/configuration/previews/
  - https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
  - https://www.cloudflare.com/plans/
tags: [website, basics, hosting, dns, deploy]
---

# What a website is made of

A website is a set of files kept somewhere safe, served to visitors by a host, and found by a name.
Around those three sit a few helpers: a directory that points the name at the host, a padlock that
proves visitors reached the real site, and a network that keeps copies close to every visitor. Knowing the parts
lets you follow what your assistant is doing and tell it what you want.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## The files

A site is made of ordinary files, the same kind of thing as a document on your computer.

- **HTML** is the content and its structure: headings, paragraphs, links, images. If a site were a
  house, HTML would be the walls and rooms.
- **CSS** (style sheets) is how the content looks: colours, fonts, spacing, layout on a phone.
- **JavaScript** is behaviour: a menu that opens, a form that checks what was typed. A simple site
  can have none.
- **Images and other media** are files the HTML points to.

A site made only of such files is called a **static site**: every visitor gets the same files. That
is enough for most first sites, and it is what your assistant will build unless you ask for more.

## The repository

A **repository** is a folder whose whole history is kept: every change, who made it, and when. It
lives on your computer and, as a copy, on a service such as GitHub. It is your backup, your record,
and the place a host can read from. [GitHub in plain words](../accounts-and-tools/github-in-plain-words.md)
explains it further.

## The host

The **host** is the computer, always on and connected, that hands your files to anyone who asks for
them. You do not run it; a company does. In the route this base teaches the host is Cloudflare,
which says that new static sites should start on its Workers product.

## The domain

The **domain** is your site's name, such as `example.com`. It is rented by the year from a
**registrar**, a company allowed to sell names, so it is a yearly cost for as long as you keep it (the price check is
on [Get a domain onto Cloudflare](../domains-and-dns/get-a-domain-onto-cloudflare.md)). You can start without one: Cloudflare gives every
site a free address ending in `workers.dev`, which it describes as fit for personal and hobby use,
and recommends your own domain for anything in production.

## DNS

**DNS** (the Domain Name System) is the directory of the internet: it turns a name into the address
of the host that serves it, much as a phone book turns a name into a number. When you add a domain
to Cloudflare, Cloudflare runs its DNS and creates the record that points the name at your site.
[Domains and DNS in plain words](../domains-and-dns/domains-and-dns-in-plain-words.md) goes further.

## The certificate

The **certificate** is what gives the browser its padlock. It proves to the visitor that they are
talking to your site and keeps what passes between them private. For a custom domain on a Cloudflare
Worker, a certificate is issued automatically; you do nothing.

## The CDN

A **CDN** (content delivery network) is many servers around the world, each keeping a copy of your
files, so a visitor is served from somewhere near them and the site loads quickly. Cloudflare's free
plan includes its CDN.

## The deploy

A **deploy** is the act of publishing one version of your files so that visitors see it. Each
deploy is a new version; the earlier ones are kept, which is what makes it possible to go back.

## Preview and production

**Production** is the live site, the one at your real address. A **preview** is a version of the
site at its own private-looking address, for you to check before it goes live. Cloudflare gives
each uploaded version its own address while the `workers.dev` address is switched on. The habit of
looking at a preview first is on [Change your site safely](change-your-site-safely.md).

## Who provides each part

| Part | What it is | Who provides it in the recommended route |
|---|---|---|
| Files | HTML, CSS, JavaScript, images | Your assistant writes them; you decide what they say |
| Repository | The folder with its full history | GitHub, a private repository on a free account |
| Host | The always-on computer that serves the files | Cloudflare Workers |
| Domain | The site's name | Optional; any registrar, or Cloudflare Registrar |
| DNS | The directory pointing the name at the host | Cloudflare, once the domain is added |
| Certificate | The padlock | Cloudflare, automatically |
| CDN | Copies near every visitor | Cloudflare, included in the free plan |
| Deploy | Publishing one version | Your assistant runs it; you approve the sign-in |
| Preview | A version to check before it is live | Cloudflare, an address per version |

## Related

- [Choose how to build your site](choose-how-to-build-your-site.md)
- [Build a site and put it live with your assistant](build-and-deploy-a-site-with-your-assistant.md)
- [The accounts you need before you build](../accounts-and-tools/the-accounts-you-need.md)
- [Why we recommend Cloudflare for most sites](../hosting/why-we-recommend-cloudflare.md)
- [Domains and DNS in plain words](../domains-and-dns/domains-and-dns-in-plain-words.md)
