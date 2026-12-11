---
title: GitHub in plain words
summary: What GitHub is and why someone who does not write code wants it. Repository, commit, branch, pull request, private and public, in plain words, and the gh command-line tool your assistant may use.
type: concept
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://docs.github.com/en/get-started/learning-about-github/githubs-plans
  - https://github.com/pricing
  - https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
  - https://cli.github.com/
  - https://cli.github.com/manual/
tags: [github, git, basics, repository]
---

# GitHub in plain words

GitHub is a service that keeps folders of files together with their complete history: every
change, when it was made and why. For a website it is the backup, the record, the place your host
reads the site from, and the place any assistant can pick the work up. You rarely type anything in
it yourself; your assistant does, and you look.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## The words

- **Repository** (often "repo"): one project's folder plus its whole history. Your site is one
  repository. A copy lives on your computer and a copy on GitHub; they are kept in step.
- **Git:** the program that records the history. GitHub is a service built around it. Your
  assistant uses git on your computer and sends the result to GitHub.
- **Commit:** a saved snapshot of the files, with a one-line message saying what changed and why.
  Read in order, the messages are the project's diary. Nothing is lost between commits: any earlier
  snapshot can be brought back.
- **Push:** sending new commits from your computer to GitHub. **Pull** is the reverse.
- **Branch:** a separate line of work. The main branch holds what is live; a new branch lets you
  try a change without touching it. If the change is good it is **merged** back; if not, the branch
  is dropped and nothing happened.
- **Pull request:** a request to merge one branch into another, shown as a page listing exactly
  what would change. It is where you look before you approve. Your assistant can open one; you read
  it and press the button.
- **Private or public:** a private repository is seen only by you and the people you invite. A
  public one can be read by anyone on the internet. Keep your site's repository private unless you
  mean to share its files.

## Why someone who does not code wants it

1. **History.** Every version of your site is kept. "What did the home page say in March?" has an answer.
2. **Backup.** If your laptop is lost, the site is not.
3. **The place the host reads from.** Cloudflare can watch the repository and publish each change
   by itself ([Connect GitHub so every change deploys itself](../hosting/connect-github-so-every-change-deploys.md)).
4. **The place any assistant can work.** The files are plain and the history explains them, so you
   can change assistant, or ask a person for help, without starting again.
5. **A safe way to change things.** Branches and pull requests let you look before anything goes
   live ([Change your site safely](../your-first-website/change-your-site-safely.md)).

## What the free plan gives

GitHub's free plan includes unlimited public repositories with all features, and unlimited private
repositories with a limited set of features. A personal website needs nothing beyond it. Paid
plans are charged per user, monthly, and add team features (for example, rules that enforce review
on a private repository) and a site published by GitHub Pages from a private repository. If you are
about to need one, see the costs table on [The accounts you need before you build](the-accounts-you-need.md);
your assistant should read [GitHub's pricing page](https://github.com/pricing) with you before you upgrade.

## The gh tool

`gh` is GitHub's own command-line tool: it lets your assistant create repositories and open pull
requests from the terminal instead of asking you to click through the website. It is optional. On
a Mac it installs with:

```
brew install gh
```

On Windows it installs through WinGet or an installer file; on Linux through the usual package
managers (apt, dnf, zypper). It must be signed in to your GitHub account once, with `gh auth login`
(the name as the tool's own help gives it); you complete that sign-in yourself, in the browser or terminal, never by pasting a
password or a token into the chat.

> Say to your assistant: "Explain in two lines what you are about to do in GitHub, then do it. Show me
> the commit message before you push."

## Related

- [The accounts you need before you build](the-accounts-you-need.md)
- [Keep passwords and tokens out of the chat](keep-secrets-out-of-the-chat.md)
- [What a website is made of](../your-first-website/what-a-website-is-made-of.md)
- [Change your site safely: preview, publish, roll back](../your-first-website/change-your-site-safely.md)
- [Connect GitHub so every change deploys itself](../hosting/connect-github-so-every-change-deploys.md)
