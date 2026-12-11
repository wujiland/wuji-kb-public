---
title: A site when your assistant can only chat
summary: Three honest ways to a website when your assistant is a chat window that cannot create files or run commands. Move to one that can build, do the hands' work yourself in the browser, or use a site builder.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://developers.cloudflare.com/workers/ci-cd/builds/
  - https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/
  - https://developers.cloudflare.com/workers/static-assets/binding/
  - https://developers.cloudflare.com/workers/configuration/routing/workers-dev/
  - https://developers.cloudflare.com/workers/platform/pricing/
  - https://code.claude.com/docs/en/overview
  - https://learn.chatgpt.com/docs/pricing
tags: [website, getting-started, chat-assistant, github, cloudflare-workers, workers-builds]
---

# A site when your assistant can only chat

A chat assistant in a browser tab can write every word of a website, but it cannot save files or
publish them. You have three ways forward: move to an assistant that can build; keep your chat
assistant and do the saving and publishing yourself, all in the browser; or use an all-in-one site
builder. Way 2 has full steps below. None of the three needs a terminal.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## Which way fits

| Way | Fits when | You give up |
|---|---|---|
| 1. Move to an assistant that can build | You are willing to install one more tool, or already pay for Claude or ChatGPT | Nothing: the main guides then apply as written |
| 2. Chat assistant, your hands, the browser | You want the site in files you own, and no new tool | Speed: each change is copied by hand, and nothing can be looked at before it is online |
| 3. An all-in-one site builder | You want to see and edit the page directly, and will pay a subscription | Owning the site as plain files; the builder's editor replaces the assistant's typing |

## Way 1: move to an assistant that can build

An assistant that can build reads and writes files and runs commands, in a folder on your computer
or a workspace in the cloud ([Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md)).
Of the options checked, only **Codex** (OpenAI) has a stated free tier: it is included in ChatGPT's
Free plan, with usage limits not stated. **Claude Code** (Anthropic) needs a Claude subscription or
an Anthropic Console account; no free tier is stated. This step can cost money, monthly or by use: see
[Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md) for the check to make
before paying. Then follow
[Build a site and put it live with your assistant](build-and-deploy-a-site-with-your-assistant.md).

## Way 2: your chat assistant writes, you save and publish in the browser

### You need

- A GitHub account and a Cloudflare account, each signed in by you in your browser
  ([The accounts you need before you build](../accounts-and-tools/the-accounts-you-need.md)).
- A chat assistant, any.
- Ten minutes to say what the site is for. A domain is optional and can come at the end.

### Steps

1. **Ask for the files.** The assistant writes three files in the chat; you check it gave all three.

   > Say to your assistant: "I want a simple website for [what], for [who]; the one thing a visitor
   > should do is [what]. I cannot run commands or save files. Write it as plain HTML and CSS with
   > no framework, as three complete files I will copy by hand: `public/index.html`, `public/style.css`
   > (linked from the page), and `wrangler.jsonc`, exactly as below with today's date."

   The third file is the settings file for Cloudflare. Cloudflare's documents give this as the whole
   configuration for a site made only of files:

   ```jsonc
   {
     "name": "my-site",
     "compatibility_date": "2026-12-04",
     "assets": { "directory": "./public" }
   }
   ```

   `name` becomes part of the address: letters, digits and dashes, at most 63 characters.
   *Check:* you have three blocks, each with its file name.

2. **Create a private repository on github.com.** New repository, any name, set to **Private**,
   with a README so it is not empty. A repository is a folder on GitHub that keeps every version.
   *Check:* the repository page opens and says Private.

3. **Add each file.** On the repository page choose **Add file**, then **Create new file**. Type the
   name exactly, including the folder: `public/index.html` (typing `/` makes the folder). Paste the
   content, then **Commit changes**. Repeat for `public/style.css` and `wrangler.jsonc`.
   *Check:* the repository shows `wrangler.jsonc` and a `public` folder holding the two others.

4. **Connect the repository to Cloudflare. You click this yourself.** In the Cloudflare dashboard:
   Workers & Pages, then Create application, then GitHub. Approve Cloudflare's access to your
   GitHub account when asked, pick the repository, then Save and Deploy. If a name is asked for, use
   exactly the `name` in `wrangler.jsonc`: Cloudflare fails the build when they differ. This is
   Workers Builds, the same connection as in
   [Connect GitHub so every change deploys itself](../hosting/connect-github-so-every-change-deploys.md).
   *Check:* a build appears, finishes, and the Worker shows an address ending in `workers.dev`.

5. **Look at it, online.** Open that address on your phone and your computer. This is the first time
   anyone, you included, sees the page. Nobody else knows the address until you share it.
   *Check:* the page shows, with its colours (if it is unstyled, the stylesheet's name or folder is wrong).

### Every later change

1. Ask the assistant for the **whole new content** of the file that changes, not a fragment.
2. On github.com open that file, choose the pencil (edit), select all, paste, **Commit changes**.
3. Cloudflare builds and republishes by itself. Reload the address after a minute or two.

To look before visitors do, choose **Create a new branch** when you commit: Cloudflare gives a
branch a preview address of its own. A bad change can be undone in the Worker's Deployments
([Change your site safely](change-your-site-safely.md)).

### What is slower, and what cannot be done this way

- **No preview on your own computer.** The first look is always online, at the live or preview address.
- **The assistant cannot see the page.** Describe what you see, or, if it accepts pictures, send a
  screenshot.
- Each change is copy, paste and commit, one file at a time. A site of a few pages stays manageable.
- On the Free plan Workers Builds gives 3,000 build minutes a month, and requests for static files
  are free (as read on Cloudflare's pages on 2026-12-04). A small site uses little of that, so way 2
  costs nothing at the `workers.dev` address; [the free plan's limits](../hosting/what-cloudflares-free-plan-gives-you.md).

### You are done when

- The site opens at its `workers.dev` address on a phone and a computer.
- Its three files are in your private repository, and an edit there republishes the site.

### If it goes wrong

- **The build fails.** The Worker's name and the `name` in `wrangler.jsonc` differ, or the file has
  a typing error. Open the build log, paste it to your assistant, ask for a corrected file.
- **"Not found" at the address.** `index.html` is not inside `public/`. Check the file's path on github.com.
- **The change does not appear.** Check the commit went to the main branch, then reload.

For your own domain, see the next section; to move the domain's directory to Cloudflare,
[Get a domain onto Cloudflare](../domains-and-dns/get-a-domain-onto-cloudflare.md) is all in the browser too.

## Way 3: an all-in-one site builder

A site builder gives you a visual editor, hosting and often the domain in one product, for a
subscription, usually monthly or yearly; have your assistant read its pricing page with you before you sign up. You see the page as you change it; you give up plain files you own and can move
([Choose how to build your site](choose-how-to-build-your-site.md)). This base does not compare
builders. What carries over: the design pages
([Tell your assistant what good looks like](../design/tell-your-assistant-what-good-looks-like.md)),
[A checklist before you publish](../checking-in-the-browser/a-checklist-before-you-publish.md), and
your domain. Your chat assistant can still write the words.

## Connect a domain you own to any host or builder

The same in every case ([Domains and DNS in plain words](../domains-and-dns/domains-and-dns-in-plain-words.md)).
The domain stays a yearly cost at the company you bought it from; buying one is covered, with its price check, on
[Get a domain onto Cloudflare](../domains-and-dns/get-a-domain-onto-cloudflare.md).

1. In the host or builder, add your domain. It shows you either DNS records to add, or two
   nameservers to switch to.
2. Sign in at the company where you bought the domain. Find its DNS or nameserver settings.
3. Enter exactly what the host showed, character for character. If you receive email at the domain
   and are switching nameservers, first make sure the new host has your email records, or mail stops.
4. Wait. A change can take up to a day. The host shows when the domain is connected.

## Related

- [Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md)
- [Build a site and put it live with your assistant](build-and-deploy-a-site-with-your-assistant.md)
- [Connect GitHub so every change deploys itself](../hosting/connect-github-so-every-change-deploys.md)
- [Start a knowledge base without GitHub](../../personal-ai/personal-knowledge-base/start-without-github.md)
- [Path: your first website](../../start/paths/your-first-website.md)
