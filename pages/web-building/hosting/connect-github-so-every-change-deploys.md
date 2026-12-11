---
title: Connect GitHub so every change deploys itself
summary: Connect your site's GitHub repository to Cloudflare Workers Builds, so a push to the main branch puts the change live and every other branch gets a preview address of its own.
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
  - https://developers.cloudflare.com/workers/wrangler/configuration/
  - https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/
tags: [hosting, cloudflare, github, deploy, workers-builds]
---

# Connect GitHub so every change deploys itself

Cloudflare Workers Builds connects a GitHub repository to your site on Cloudflare. After that, every change pushed to
the production branch (usually `main`) is built and put live by Cloudflare, and a change pushed to any other branch
gets a preview build at its own address. Nobody needs to run a deploy command again.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## Why bother

Without it, the site goes live only when someone runs the deploy command from a computer that is set up for it. With
it, GitHub is the one place a change has to reach: you, your assistant, or a second computer can all publish by pushing,
and the build log at Cloudflare records what went live and when. Branches give you a preview to look at before a change
reaches the real site.

## You need

- A GitHub account and your site in a repository on it: see [GitHub in plain words](../accounts-and-tools/github-in-plain-words.md).
- A Cloudflare account, signed in by you: see [The accounts you need before you build](../accounts-and-tools/the-accounts-you-need.md).
- A site that already deploys to Cloudflare Workers from that repository, with a Wrangler settings file
  (`wrangler.toml` or `wrangler.jsonc`) in it: see [Build a site and put it live with your assistant](../your-first-website/build-and-deploy-a-site-with-your-assistant.md).

## Steps

1. **Check the name matches.** The assistant opens the Wrangler settings file and reads the `name` line. The Worker's
   name in the Cloudflare dashboard must be exactly the same, or the build fails. If you created the Worker by
   deploying from the repository, they already match.
   - Check: the assistant tells you the name, and you see the same name under Workers & Pages in the dashboard.
2. **Make sure the repository is up to date on GitHub.** The assistant commits and pushes any work that is only on your
   computer, because Cloudflare builds what is on GitHub, not what is on your machine.
   - Check: the latest change shows on the repository's page on GitHub.
3. **Connect the repository. You do this yourself, in the browser.** Two ways in:
   - for the Worker you already have: open it in the dashboard, then Settings, then Builds, then Connect;
   - or, if the site has never been deployed to Cloudflare, to create its Worker from the repository: Workers & Pages, then Create application, then GitHub, pick the
     repository, then Save and Deploy.
   If Cloudflare asks for access to your GitHub account, you approve it yourself; the assistant never needs your
   GitHub password.
   - Check: the Worker's Builds settings show the repository and the production branch.
4. **Try it with a small change.** Ask your assistant to change one word on the site, commit it and push to the
   production branch.
   - Check: a build appears in the Worker's build list, finishes, and the live site shows the new word.
5. **Try a preview.** Ask your assistant to make a change on a new branch and push that branch.
   - Check: a preview build runs and gives its own address. The change shows there and not on the live site.

> Say to your assistant: "Our site is on Cloudflare Workers. Check the Worker name in the Wrangler file, push
> everything to GitHub, and tell me the steps to connect the repository in Workers Builds. I will click them."

## What it costs

Nothing, for a small site. On the Free plan Workers Builds gives 3,000 build minutes a month and runs one build at a
time, as read on Cloudflare's page on 2026-12-04. A small static site takes a small part of that. Build logs are kept
for 90 days. More minutes come only with the paid Workers plan, charged monthly. This step can cost money only if you
outgrow the free minutes: the paid plan, and the instruction to check its price first, are on
[What Cloudflare's free plan gives you](what-cloudflares-free-plan-gives-you.md).

## You are done when

- A push to the production branch puts the change live without anyone running a deploy command.
- A push to another branch produces a preview address, and the live site is unchanged.

## If it goes wrong

- **The build fails.** Check the names first: the `name` in the Wrangler file and the Worker's name in the dashboard
  must be identical, and Cloudflare fails the build when they are not. Ask your assistant to read the build log, which shows the error.
- **The build succeeds but the site is unchanged.** Check the push went to the production branch named in the Builds
  settings, not another branch.
- **A bad change went live.** Roll back to the previous version in the Worker's Deployments (Cloudflare keeps the last
  100 versions), then fix the change on a branch. See [Change your site safely: preview, publish, roll back](../your-first-website/change-your-site-safely.md).
- **Two builds wait in line.** The Free plan runs one build at a time; the second starts when the first ends.

## Related

- [Change your site safely: preview, publish, roll back](../your-first-website/change-your-site-safely.md)
- [GitHub in plain words](../accounts-and-tools/github-in-plain-words.md)
- [What Cloudflare's free plan gives you](what-cloudflares-free-plan-gives-you.md)
- [Look at your site before anyone else does](../checking-in-the-browser/look-at-your-site-before-anyone-else-does.md)
- [Keep passwords and tokens out of the chat](../accounts-and-tools/keep-secrets-out-of-the-chat.md)
