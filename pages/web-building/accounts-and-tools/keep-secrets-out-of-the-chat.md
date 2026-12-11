---
title: Keep passwords and tokens out of the chat
summary: Why a password or a key never goes into a conversation with an assistant, what you do yourself instead (sign in in the browser, enter a token where it is stored), how to make a narrow Cloudflare API token, and what to do if one leaks.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://developers.cloudflare.com/fundamentals/api/get-started/create-token/
  - https://developers.cloudflare.com/agent-setup/
tags: [security, secrets, tokens, passwords, assistants]
---

# Keep passwords and tokens out of the chat

A conversation with an assistant is a record: it is stored, it may be read again, and it may be
copied elsewhere. A **token** (also called an API key) is a key: whoever holds it can act on your
account with its permissions, without your password. So passwords, codes and tokens never go into
the chat. You sign in yourself in the browser, and when a tool truly needs a token, you make it
narrow and put it where it is stored, not in the conversation.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## You need

- Your accounts, each with its own password in a password manager and two-step sign-in on
  ([The accounts you need before you build](the-accounts-you-need.md)). Some password managers are
  free and some charge monthly or yearly: see that page's costs table before you choose one.
- An assistant that runs commands on your computer
  ([Choose an assistant that can build](choose-an-assistant-that-can-build.md)).

## Steps

1. **Let sign-ins happen in the browser.** Where a tool your assistant uses can sign in through a
   browser window, as Cloudflare's tools for publishing and for assistants do, use that. The
   assistant starts it; you sign in and approve there. The tool keeps its own access on your
   computer, and nothing secret passes through the chat.

   *Check:* after you approve, the assistant's command carries on without asking you for anything.

2. **When a token is truly needed, make it yourself and make it narrow.** In Cloudflare, go to
   My Profile, then API Tokens (or Manage Account, then API Tokens, for a token that belongs to the
   account), and choose Create Token. Then:
   - give it only the permissions the task needs, and **Read** rather than **Edit** wherever reading is enough;
   - give it an end date;
   - limit it to your own IP address if you can.

   Cloudflare shows the token once. Copy it straight into your password manager. Cloudflare
   tokens begin with `cfut_`, which makes them easy to recognise if one turns up where it should not.

   > Say to your assistant: "Tell me exactly which permissions this token needs and why. I will create
   > it myself. Do not ask me to paste it here."

   *Check:* you can name what the token can do, and when it stops working.

3. **Put the token where it is used, not in the chat.** Two safe places: a prompt in the terminal
   that asks for it and hides what you type, or the secrets setting of the service that uses it.
   The assistant starts the command that asks; you paste the token into that prompt yourself.

   *Check:* scroll back through the conversation; the token does not appear in it.

4. **Keep secrets out of the repository too.** Ask the assistant to make sure no file holding a
   password or token is ever committed, and to tell you if it finds one.

   *Check:* the assistant confirms which files are kept out of git and why.

## What the assistant should refuse to ask for

A well-behaved assistant never asks you to type into the conversation:

- a password, or the answer to a security question;
- a two-step sign-in code, or a recovery code;
- a token, an API key or a private key;
- a payment card number.

If one asks, say no and ask it to start the browser sign-in or the hidden terminal prompt instead.
If you have pasted one by mistake, treat it as leaked.

## You are done when

- Every sign-in for your site's accounts happened in your browser, by you.
- Any token you made has narrow permissions and an end date, and lives only in your password
  manager and the place that uses it.
- No password, code or token appears anywhere in the conversation or the repository.

## If it goes wrong

- **A token was pasted into a chat, a file or a commit.** Delete it at once on the API Tokens page
  where it was made, then make a new one, narrower if you can, and put the new one where it belongs.
  Deleting a line from the chat or the file does not make the old token safe; only revoking it does.
- **A password was pasted.** Change it on the service, check that two-step sign-in is still on, and
  look at the account's recent activity for anything you did not do.
- **The browser sign-in does not open.** Ask the assistant to print the sign-in address so you can
  open it yourself; still complete it in the browser.
- **A tool insists on a token you do not understand.** Stop and ask the assistant what the token
  would allow. If the answer is "everything", do not make it.

## Related

- [The accounts you need before you build](the-accounts-you-need.md)
- [GitHub in plain words](github-in-plain-words.md)
- [Choose an assistant that can build](choose-an-assistant-that-can-build.md)
- [Build a site and put it live with your assistant](../your-first-website/build-and-deploy-a-site-with-your-assistant.md)
- What to add after launch (for members; not open yet)
