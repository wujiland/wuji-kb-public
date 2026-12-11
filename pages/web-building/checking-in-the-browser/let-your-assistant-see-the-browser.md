---
title: Let your assistant see the browser
summary: An assistant that can open, click and screenshot your site catches its own mistakes. The browser tools available on 2026-12-04, what each needs, how to ask for a check, and how to keep your accounts safe.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://github.com/ChromeDevTools/chrome-devtools-mcp
  - https://github.com/microsoft/playwright-mcp
  - https://code.claude.com/docs/en/chrome
  - https://code.claude.com/docs/en/desktop
tags: [testing, browser, assistants, mcp]
---

# Let your assistant see the browser

An assistant that cannot see the page is guessing: it writes code it believes is right and waits for
you to find out. One that can open the page, take a screenshot and read the errors catches most of its
own mistakes before you look. Several tools give an assistant that sight; pick the one that fits the
assistant you already use.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## You need

- An assistant that can work with files and run tools on your computer. See [Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md).
- A site with a preview you can open. See [Look at your site before anyone else does](look-at-your-site-before-anyone-else-does.md).
- For most tools below, Node.js (the program that runs JavaScript tools on your computer). Your assistant can check whether you have it.

## The tools

Several of these are **MCP servers**. MCP (Model Context Protocol) is a standard way to plug a tool into
an assistant; once plugged in, the assistant can call the tool by itself.

| Tool | What it gives the assistant | What it needs |
|---|---|---|
| Chrome DevTools MCP | Control of Chrome and its developer tools | Node.js (a long-term-support version) and the current stable Chrome |
| Playwright MCP | A browser it can drive: open, click, type, screenshot | Node.js 20 or later |
| Claude in Chrome | Claude Code working in your own Chrome through an extension | A Chrome Web Store extension (version 1.0.36 or later); a direct Anthropic plan (Pro, Max, Ultra, Team or Enterprise) signed in with `/login`, not an API key; Chrome or Edge (Brave, Arc and similar also listed); not available under WSL |
| Claude desktop app, Code tab | A built-in Browser pane: previews your site, takes screenshots, reads the page, clicks | The desktop app, which needs a paid subscription |

Chrome DevTools MCP and Playwright MCP come from public GitHub repositories and need no plan of their own. Claude in Chrome and the desktop app's Code tab need a paid
Claude plan, charged monthly or yearly; that cost, and the check to make before paying, are on
[Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md).

### How each is added

**Chrome DevTools MCP**, in Claude Code, two commands typed one at a time:

```
/plugin marketplace add ChromeDevTools/chrome-devtools-mcp
/plugin install chrome-devtools-mcp@chrome-devtools-plugins
```

In another assistant that takes an MCP configuration, the server is started with
`npx -y chrome-devtools-mcp@latest`.

**Playwright MCP**, in Claude Code:

```
claude mcp add playwright npx @playwright/mcp@latest
```

**Claude in Chrome**: install the extension from the Chrome Web Store yourself, then start Claude Code
with `claude --chrome`, or type `/chrome` inside it.

**Claude desktop app**: open the Code tab and the Browser pane with Cmd+Shift+B (Mac) or Ctrl+Shift+B
(Windows). A file named `.claude/launch.json` in your project tells it how to start your preview; your
assistant writes it. External sites open in a clean browser profile and need your approval.

## Steps

1. **Choose one tool.** If you already use Claude Code or the Claude desktop app, start with what it
   offers; otherwise ask your assistant which of the tools above it supports. Check: the assistant names
   the tool and says what it needs.

2. **Let the assistant add it; you approve.** The assistant runs an install line that goes in the terminal;
   a line starting with `/` is typed by you into Claude Code itself. You approve any prompt, install an
   extension or sign in yourself. Check: ask "Can you open a web page now?" and it opens one; if it cannot,
   start a new session and ask again.

3. **Ask it to look before you do.**
   > Say to your assistant: "Open the preview, take a screenshot at phone width and at desktop width,
   > read the console, and tell me what looks wrong before I look."

   Check: you get two screenshots and a list, or a clear "nothing found" with what it checked.

4. **Make it part of every change.**
   > Say to your assistant: "After every change to a page, open it at 375 and 1280 pixels wide, compare
   > it with DESIGN.md, and fix what is off before you tell me it is done."

   The design file is described in A design file your assistant follows (for members; not open yet).

5. **Still look yourself.** The assistant catches layout faults and errors well; you are still the
   judge of whether the words are right and the site feels right.

## Keep your accounts safe

A browser the assistant drives can be signed in to your accounts: email, bank, shop, social media. Anything
the page can do, the assistant can then do.

- **Use a separate browser profile for the assistant**, signed in to nothing. Chrome, Edge and Firefox
  all let you add a second profile with its own sign-ins.
- **Never let it handle sign-ins or payments.** When a page asks for a password, a code or a card, you
  type it yourself, or the assistant stops. See [Keep passwords and tokens out of the chat](../accounts-and-tools/keep-secrets-out-of-the-chat.md).
- **Point it at your own site.** A page from elsewhere can contain text written to mislead an assistant.
  Keep its browsing to your previews and the documentation you asked it to read.
- **Keep approvals on** where the tool offers them, and read what it asks before you click yes.

## You are done when

- Your assistant can open your preview, screenshot it at two widths and read the console.
- It does this after each change, before telling you a page is finished.
- Its browser profile is signed in to nothing.

## If it goes wrong

- **The install fails.** Ask the assistant to check the version of Node.js against the table above.
- **The browser opens but shows a blank page.** The preview is probably not running; ask it to start the
  preview first.
- **It says it has no browser tool.** Not every assistant supports every tool; ask which it supports,
  or use [Look at your site before anyone else does](look-at-your-site-before-anyone-else-does.md) by hand.

## Related

- [Look at your site before anyone else does](look-at-your-site-before-anyone-else-does.md)
- [A checklist before you publish](a-checklist-before-you-publish.md)
- [Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md)
- [Keep passwords and tokens out of the chat](../accounts-and-tools/keep-secrets-out-of-the-chat.md)
