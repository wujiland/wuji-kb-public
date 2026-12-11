---
title: Build a site and put it live with your assistant
summary: End to end for a non-engineer with a coding assistant. Describe the site, let the assistant build plain files, look at them locally, keep them in a private GitHub repository and publish them on Cloudflare Workers.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://developers.cloudflare.com/workers/static-assets/get-started/
  - https://developers.cloudflare.com/workers/static-assets/binding/
  - https://developers.cloudflare.com/workers/wrangler/configuration/
  - https://developers.cloudflare.com/workers/configuration/routing/workers-dev/
  - https://developers.cloudflare.com/workers/platform/limits/
  - https://developers.cloudflare.com/workers/platform/pricing/
tags: [website, guide, deploy, cloudflare-workers, github, getting-started]
---

# Build a site and put it live with your assistant

You describe the site in three sentences; your assistant writes it as plain files, shows it to you
on your own computer, keeps it in a private GitHub repository and publishes it on Cloudflare. You
sign in, look and decide; the assistant types. At the end the site is live at a free `workers.dev`
address that anyone can open.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## You need

- A GitHub account and a Cloudflare account, each signed in by you in your browser
  ([The accounts you need before you build](../accounts-and-tools/the-accounts-you-need.md)).
- An assistant that can read and write files and run commands on your computer
  ([Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md)).
- Ten minutes to say what the site is for. No code, and no domain: both can come later.
- Optional: a design direction you have already chosen, or a `DESIGN.md` file
  ([Tell your assistant what good looks like](../design/tell-your-assistant-what-good-looks-like.md)).
  If you have one, ask the assistant to keep it in the project folder and follow it.

## Steps

1. **Say what the site is for and who it is for.** Three sentences: what it is, who will visit,
   and the one thing a visitor should do or learn. Add any words, pictures or colours you already have.

   > Say to your assistant: "I want a simple website. It is for [what]. The people who visit are
   > [who], and the one thing they should do is [what]. Please build it as plain HTML and CSS files,
   > with no framework, and ask me before you add anything I did not mention."

   *Check:* the assistant repeats the plan back in its own words before writing anything.

   If you have a picture of how the site should look (a screenshot, a sketch, a mock-up), give it to
   the assistant now and follow "If you already have a picture of what you want" on
   [Tell your assistant what good looks like](../design/tell-your-assistant-what-good-looks-like.md).

2. **The assistant makes a project folder and a first plain site.** It creates a folder, puts the
   site's files in a `public` folder inside it (at least an `index.html`, the home page), and adds
   a small settings file for Cloudflare's command-line tool, **Wrangler**. For a site made only of
   files, Cloudflare's documents give this as the whole configuration, in `wrangler.jsonc`:

   ```jsonc
   {
     "name": "my-site",
     "compatibility_date": "2026-12-04",
     "assets": { "directory": "./public" }
   }
   ```

   `name` becomes part of the site's address: letters, digits and dashes, at most 63 characters.
   `compatibility_date` is required; the assistant sets it to the day you start.
   The Wrangler commands below run through `npx`, which comes with Node.js; if your computer lacks
   it, the assistant will say so and help you install it. (Cloudflare also offers a starter,
   `npm create cloudflare@latest -- my-static-site`, choosing the Hello World example and Static
   site; either way ends in the same place.)

   *Check:* you can open the folder and see `public/index.html` and `wrangler.jsonc`.

3. **Look at it on your own computer.** The assistant runs:

   ```
   npx wrangler dev
   ```

   It prints a local address; open it in your browser. Nobody else can see this. Ask for changes in
   plain words ("bigger heading", "put the contact details at the bottom") until you like it. If
   your assistant can see a browser, it can check the page itself
   ([Let your assistant see the browser](../checking-in-the-browser/let-your-assistant-see-the-browser.md)).

   *Check:* the page looks right on a narrow window as well as a wide one
   ([Look at your site before anyone else does](../checking-in-the-browser/look-at-your-site-before-anyone-else-does.md)).

4. **Keep it in a private GitHub repository.** On github.com, create a new, empty repository and
   set it to **Private**. Give the assistant its address. The assistant records the files as a
   first commit (a saved snapshot with a note) and sends them to GitHub. If GitHub asks you to sign
   in, that window is yours to complete. If git cannot sign in by itself, GitHub's `gh` tool, signed
   in once by you, is the usual way through ([GitHub in plain words](../accounts-and-tools/github-in-plain-words.md)).

   > Say to your assistant: "Put this folder under git, make sure nothing secret is included, commit
   > it with a clear message, and push it to the private repository at [address]."

   *Check:* refresh the repository page on github.com and see your files, marked Private.

5. **Publish it on Cloudflare.** The assistant runs:

   ```
   npx wrangler deploy
   ```

   The first time, the assistant first runs Wrangler's own browser sign-in, `npx wrangler login`
   (the name as Wrangler 4's own help gives it), and a browser window opens. **You** sign in and
   allow access there. On a brand-new Cloudflare account Wrangler may also ask you to choose the
   name of your `workers.dev` address; choose one, it is yours from then on. The assistant never needs your password or a key in the chat
   ([Keep passwords and tokens out of the chat](../accounts-and-tools/keep-secrets-out-of-the-chat.md)).

   *Check:* the command ends by printing an address of the form
   `my-site.<your-subdomain>.workers.dev`.

6. **Open the live site.** Visit that address on your phone and your computer.

   *Check:* it shows the same page you approved in step 3.

## You are done when

- The site opens at its `workers.dev` address on a phone and a computer.
- The same files are in your private GitHub repository, with at least one commit.
- You signed in to both services yourself, and no password or key appears anywhere in the chat.

Hosting on the free plan costs nothing: Cloudflare serves requests for static files free and without a
limit, as read on its pricing page on 2026-12-04; the other limits are on
[What Cloudflare's free plan gives you](../hosting/what-cloudflares-free-plan-gives-you.md). The assistant may be a
paid subscription; see [Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md).

## If it goes wrong

- **"npx: command not found", or a Node.js error.** Node.js is missing or old. Ask the assistant to
  check and install it, then repeat the step.
- **The sign-in window never opens, or says access was denied.** Make sure you are signed in to
  the right Cloudflare account in your usual browser, then ask the assistant to start the sign-in again.
- **Wrangler asks for an API token, or says it is not in an interactive terminal.** Do not make a
  token to paste into the chat. Ask the assistant to run Wrangler's browser sign-in instead, or to
  give you the command to run yourself in your own terminal window; then deploy again.
- **The deploy fails on the name.** The `name` in `wrangler.jsonc` must be letters, digits and dashes
  only, up to 63 characters. Ask the assistant to change it.
- **The live address shows a "not found" error.** With no script, Cloudflare answers 404 for any
  file it cannot find. Check that `index.html` is inside the folder named in `assets.directory`.
- **The page looks different live.** Usually a file left out or a link with the wrong capitals.
  Ask the assistant to compare the live page with the local one.
- **GitHub refuses the push.** The repository address is wrong or you are not signed in. Sign in
  yourself in the window GitHub opens; never paste a password into the chat.

## Next steps

- A domain of your own, a yearly cost (the price check is on that page): [Get a domain onto Cloudflare](../domains-and-dns/get-a-domain-onto-cloudflare.md).
- Publish on every change, with previews: [Connect GitHub so every change deploys itself](../hosting/connect-github-so-every-change-deploys.md).
- Make it look the way you want: [Tell your assistant what good looks like](../design/tell-your-assistant-what-good-looks-like.md).
- Change it later without breaking it: [Change your site safely](change-your-site-safely.md).

## Related

- [What a website is made of](what-a-website-is-made-of.md)
- [Choose how to build your site](choose-how-to-build-your-site.md)
- [A checklist before you publish](../checking-in-the-browser/a-checklist-before-you-publish.md)
- [What Cloudflare's free plan gives you](../hosting/what-cloudflares-free-plan-gives-you.md)
- [Path: your first website](../../start/paths/your-first-website.md)
