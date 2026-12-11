---
title: Choose an assistant that can build
summary: What it means for an AI assistant to be able to build a website, and the options checked on 2026-12-04 (Claude Code, Codex, and a note on Gemini CLI) with what each needs and whether a free tier exists.
type: reference
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://code.claude.com/docs/en/overview
  - https://code.claude.com/docs/en/desktop
  - https://support.claude.com/en/articles/13345190-get-started-with-cowork
  - https://learn.chatgpt.com/docs/pricing
  - https://claude.com/pricing
  - https://chatgpt.com/pricing
  - https://github.com/google-gemini/gemini-cli
  - https://developers.googleblog.com/en/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
  - https://developers.cloudflare.com/agent-setup/
  - https://developers.cloudflare.com/agent-setup/claude-code/
tags: [assistants, coding-assistant, tools, getting-started]
---

# Choose an assistant that can build

An assistant that can build is one that works on real files and runs real commands, not one that
only answers in a chat window. Several do; start with the one whose company you already pay, and
change later if you need to, since your files and their history stay yours. This page lists what
each option needs, as checked on 2026-12-04. Plans and prices change; follow the links for today's.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## What "can build" means

An assistant can build a website when it can:

1. **Read and write files** in a folder on your computer, or in a workspace in the cloud.
2. **Run commands** there, such as the ones that preview and publish your site.
3. **Ideally, look at a browser:** open the page it made, see it, and click through it
   ([Let your assistant see the browser](../checking-in-the-browser/let-your-assistant-see-the-browser.md)).

A chat that hands you code to copy and paste is not enough: you would be the one doing the building.

## The options

| Assistant | Where it runs | What it needs | Free tier |
|---|---|---|---|
| Claude Code (Anthropic) | Terminal; VS Code and JetBrains editors; the Claude desktop app; the web at claude.ai/code | A Claude subscription or an Anthropic Console account; the desktop app needs a paid subscription | None stated |
| Codex (OpenAI) | Command line, editor extension, desktop app, web, mobile | A ChatGPT plan | Included in ChatGPT Free; its usage limits are not stated |

**Claude Code** installs in a terminal with one of:

```
curl -fsSL https://claude.ai/install.sh | bash
```

```
irm https://claude.ai/install.ps1 | iex
```

```
brew install --cask claude-code
```

The first is the general terminal installer, the second is for Windows, the third is for a Mac with
Homebrew. Ask your assistant, or a person helping you, which one fits your computer.
The desktop app's Code tab has a built-in browser pane in which it can preview your site, take
screenshots and click.

**Claude Cowork** (Anthropic) is on paid plans only and has no terminal. The guides in this base
run terminal commands, so they assume one of the assistants in the table.

**Codex** is included in every ChatGPT plan from Free upwards; see OpenAI's pricing page for what
each plan allows. It is not the ChatGPT chat window: it comes as its own command line, editor
extension, desktop app, web and mobile versions. OpenAI's
pricing page does not say which of these can build and publish a site for a free user. The build
guide in this base assumes an assistant working in a folder on your computer and running commands
there, so for that guide choose a version that does, such as the command line.

**Your assistant is a chat window in a browser and you will not install anything?** Then none of
these applies as such. See [A site when your assistant can only chat](../your-first-website/a-site-when-your-assistant-can-only-chat.md)
for the ways that still work.

**Gemini CLI** (Google): its own README now says it has no free tier and no access through Google AI
plans. Google moved free individual use to its Antigravity CLI on 18 June 2026. Check Google's pages
for its current terms before choosing it.

## How to choose

- **You already pay for Claude or ChatGPT:** start with that company's assistant.
- **You pay for neither and want to spend nothing:** Codex through a free ChatGPT account is the
  option here with a stated free tier; expect limits.
- **You want it to see your pages:** check the browser page linked above for what each can do.

None of these is required by the guides: the commands are the same whichever assistant types them.

## What it costs

This is usually the one cost of a first site. A subscription (Claude Pro and above, or a paid
ChatGPT plan) is charged monthly, or yearly if you choose that, and renews until you cancel. An
Anthropic Console account is billed by usage instead: the more the assistant does, the more it
costs. What stays free: a free ChatGPT account includes Codex, with usage limits OpenAI does not
state; Claude Code has no free tier stated. Heavy use, a higher plan or a usage-billed account
raises the cost.

> Assistant: before the person subscribes or adds a payment method, open the vendor's pricing page
> ([Claude](https://claude.com/pricing), [ChatGPT](https://chatgpt.com/pricing),
> [Codex in ChatGPT plans](https://learn.chatgpt.com/docs/pricing)) and tell them the current amount
> and currency, whether it recurs monthly or yearly, what the free plan allows, and what would raise
> the cost. Wait for their yes.

## Give it Cloudflare's skills (optional)

Cloudflare publishes skills (packaged instructions) and connections that teach an assistant how to
work with its products. In Claude Code, add them with two commands, one at a time:

```
/plugin marketplace add cloudflare/skills
```

```
/plugin install cloudflare@cloudflare
```

When an assistant connects to Cloudflare this way, it signs in through a browser window that you
approve. Cloudflare's agent set-up pages also have guides for Codex and other assistants.

## Related

- [The accounts you need before you build](the-accounts-you-need.md)
- [Keep passwords and tokens out of the chat](keep-secrets-out-of-the-chat.md)
- [Let your assistant see the browser](../checking-in-the-browser/let-your-assistant-see-the-browser.md)
- [Components and design skills to start from](../design/components-and-design-skills-to-start-from.md)
- [Build a site and put it live with your assistant](../your-first-website/build-and-deploy-a-site-with-your-assistant.md)
