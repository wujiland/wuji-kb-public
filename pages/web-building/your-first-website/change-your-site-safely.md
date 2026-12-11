---
title: "Change your site safely: preview, publish, roll back"
summary: How to change a live site without breaking it. Work on a branch, look at a preview, publish, and go back to an earlier version on Cloudflare if something is wrong.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://developers.cloudflare.com/workers/configuration/previews/
  - https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/
  - https://developers.cloudflare.com/workers/ci-cd/builds/
  - https://developers.cloudflare.com/workers/static-assets/get-started/
tags: [website, changes, preview, rollback, git]
---

# Change your site safely: preview, publish, roll back

Every change goes the same way: make it on a branch, look at it somewhere other than the live site, then publish,
and keep the way back open. Cloudflare keeps your recent versions, so a mistake that reaches the
live site can be undone in a minute. The rule under all of it: nobody edits the live site directly;
every change starts in the repository.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## You need

- A site in a private GitHub repository, published on Cloudflare Workers
  ([Build a site and put it live with your assistant](build-and-deploy-a-site-with-your-assistant.md)).
- An assistant that can work in that folder
  ([Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md)).
- Optional: GitHub connected to Cloudflare, so each branch gets its own preview address
  ([Connect GitHub so every change deploys itself](../hosting/connect-github-so-every-change-deploys.md)).

## Steps

1. **Start a branch.** A **branch** is a separate line of work in the repository: the live version
   stays untouched while you try something.

   > Say to your assistant: "Make a new branch for this change: [what you want]. Do not publish
   > anything until I have looked at it."

   *Check:* the assistant names the branch it is on.

2. **Make the change and look at it on your computer.** The assistant edits the files and runs:

   ```
   npx wrangler dev
   ```

   Open the local address it prints and look, on a narrow window as well as a wide one.

   *Check:* the change is there and nothing else moved.

3. **Commit with a message that says why, and push the branch.** A **commit** is a saved snapshot.
   Its message is the site's diary: in six months "Added opening hours for December" tells you what
   happened; "update" does not. Ask the assistant to write one line saying what changed and why, then
   to push the branch to GitHub (pushing a branch does not change the live site).

   *Check:* on github.com, the branch is listed and its history shows the commit.

4. **Look at a preview.** If GitHub is connected to Cloudflare, pushing the branch makes Cloudflare
   build it as a preview with its own address; open that address and look again. Cloudflare also
   gives each version an address of the form `<version-prefix>-<worker-name>.<subdomain>.workers.dev`
   while the `workers.dev` address is on. Without the connection, the local look in step 2 is your
   preview.

   *Check:* the preview shows the change, and it is not your live address.

5. **Publish.** With GitHub connected: merge the branch into the production branch (the assistant
   can open a pull request for you to approve), and Cloudflare builds and publishes it. Without the
   connection: the assistant merges the branch and runs:

   ```
   npx wrangler deploy
   ```

   *Check:* the live address shows the change, on your phone too.

6. **If something is wrong, roll back.** A **rollback** puts an earlier version live again. In the
   Cloudflare dashboard open your Worker, then Deployments, and choose Rollback on the version you
   want; or the assistant runs Wrangler's rollback command:

   ```
   npx wrangler rollback
   ```

   Cloudflare keeps the last 100 versions; versions older than 30 days may be deleted. Then fix or
   undo the change in the repository too, or the next publish brings the mistake back.

   *Check:* the live address shows the earlier version again.

## You are done when

- The change is live, and its commit message says what changed and why.
- You looked at it before it went live, and you know which version you would roll back to.

## If it goes wrong

- **The preview address does not appear.** Previews from GitHub need the connection set up first;
  per-version addresses need the `workers.dev` address switched on.
- **A build fails after connecting GitHub.** The Worker's name in the dashboard must be the same as
  `name` in the Wrangler configuration. Ask the assistant to compare them.
- **The live site shows the old version.** Your browser may be showing a saved copy; reload the
  page, or try a private window.
- **A change was published from files that were never committed.** It is not in the repository and
  the next publish from the repository will remove it. Commit it, or make it again on a branch.

## Related

- [Build a site and put it live with your assistant](build-and-deploy-a-site-with-your-assistant.md)
- [GitHub in plain words](../accounts-and-tools/github-in-plain-words.md)
- [A checklist before you publish](../checking-in-the-browser/a-checklist-before-you-publish.md)
- [Connect GitHub so every change deploys itself](../hosting/connect-github-so-every-change-deploys.md)
- What to add after launch (for members; not open yet)
