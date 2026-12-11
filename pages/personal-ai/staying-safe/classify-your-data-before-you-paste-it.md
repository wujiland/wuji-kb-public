---
title: Classify your data before you paste it
summary: "Four levels, public, internal, confidential and restricted, decide what may go to which assistant. Use placeholders for the rest, and if something restricted slips into a chat, rotate it first and keep the conversation."
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
tags: [security, data-classification, privacy]
---

# Classify your data before you paste it

Before anything goes into an assistant, put it in one of four levels: **public**, **internal**,
**confidential** or **restricted**. Each level says which tools it may go to. Restricted material
(passwords, keys, recovery phrases, raw financial or identity records) never goes to any assistant.
For the rest, use placeholders and put the real values back by hand. If something restricted slips in,
rotate it first, then deal with the conversation.

## You need

- A list of the assistants you use and whose accounts they are on (personal, work, a client's).
- A password manager ([Keep passwords and tokens out of the chat](../../web-building/accounts-and-tools/keep-secrets-out-of-the-chat.md)).

## The four levels

| Level | Examples | Where it may go |
|---|---|---|
| **Public** | Published articles, your public website, open documentation | Any assistant |
| **Internal** | Your own notes and plans, drafts, non-sensitive work material | Assistants you trust with that account, and that your employer or client has approved for their material |
| **Confidential** | Contracts, client work, other people's names attached to their affairs, non-public figures | Approved assistants only, and with identifiers replaced by placeholders |
| **Restricted** | Passwords, tokens, API keys, recovery phrases, private keys, identity documents, raw financial or transaction records, other people's personal data | **Never**, to any assistant |

Two lines that hold at every level:

- **Approval of a tool is not approval of every kind of data.** A work-approved assistant is still the
  wrong place for a client's passport scan.
- **Other people's data is theirs.** If you would need their permission to email it, you need it to
  paste it.

## Steps

1. **Classify before you paste.** Ask: which level is this? If you are unsure, treat it as the higher
   level. Check: you can name the level of what you are about to paste.
2. **Replace identifiers with placeholders.** `YOUR_API_KEY`, `client-A`, `supplier-1`, `ACCOUNT_NO`.
   Keep a note of the mapping outside the chat; substitute back by hand in the final document. Check:
   the prompt still makes sense to a stranger, and identifies nobody.
3. **Describe shape, not content,** when you can. "A spreadsheet with a row per invoice and these
   columns" often gets you the formula or the script without sharing a single row.
4. **Keep infrastructure detail out.** Hostnames, internal addresses, account numbers and the details
   of how your systems are protected help an attacker more than they help the assistant.
5. **Watch the files as well as the chat.** Instruction files, memory, backups and synced folders are
   where restricted material creeps in unnoticed. Scan them now and then.

> Say to your assistant: "Before I share this, tell me if anything in it looks like a password, key,
> personal identifier or account number, and suggest placeholders."

## If something restricted slips in

Do these in order:

1. **Stop the session.**
2. **Rotate first.** Change the password, revoke and reissue the token or key, now, before anything
   else. A secret seen is a secret spent.
3. **Do not delete the conversation.** You, or whoever must assess it, need to see exactly what was
   exposed and to whom. Deleting removes the evidence, not the exposure.
4. **Tell whoever needs to know.** If it was an employer's or a client's material, report it promptly,
   by their process; some set a short deadline for reporting. Self-reporting quickly is what matters; good
   organisations do not punish it, and hiding it is the serious failure.
5. **Write down what happened** and add one line to your own guardrails so it does not repeat
   ([A personal guardrail file](a-personal-guardrail-file.md)).

## You are done when

- You can classify what you are about to paste without thinking long.
- No restricted item is in any chat, instruction file, memory or backup you control.

## If it goes wrong

- **The assistant asks for a password or token.** Refuse. Sign-ins happen in the browser and secrets
  go where they are stored, not into the chat.
- **You realise later something confidential went to the wrong assistant.** Treat it like a slip:
  stop, assess, tell whoever owns it.

## Related

- [Five habits for your first week with AI](../../ai-fundamentals/how-assistants-work/five-habits-for-your-first-week-with-ai.md)
- [Prompt injection: the tells and what to do](prompt-injection-tells-and-responses.md)
- [A personal guardrail file](a-personal-guardrail-file.md)
- [Keep passwords and tokens out of the chat](../../web-building/accounts-and-tools/keep-secrets-out-of-the-chat.md)
- Back up your AI set-up, and test the restore (for members; not open yet)
