---
title: Social engineering aimed at people who build with AI
summary: The tricks used against people who build software or run tools, often with AI's help - the coding test that is the attack, the deepfaked call asking for an install, the deadline, the fake update, the unknown extension - and the habits that defeat each.
type: reference
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
tags: [security, social-engineering, supply-chain]
---

# Social engineering aimed at people who build with AI

People who build with AI run code, install tools and grant access more often than most, which makes
them a target. The attacks rarely break anything technical; they persuade you to run, install or
approve something yourself. Most share one feature: **pressure of time**. Learn the patterns below,
and keep one rule: never run code or install anything because a stranger, or a rushed situation, asked
you to.

Who is targeted most: anyone in a sector that holds money or client assets, anyone with access to
production systems, and anyone whose computer holds tokens for other people's systems. That is most
builders.

## The patterns

| Pattern | What it looks like | Why it works | The habit that defeats it |
|---|---|---|---|
| **The "skills test"** | A recruiter or interviewer sends a project to clone and run, or asks you to run a command during a call | The conversation *is* the attack: the code steals tokens, keys or saved credentials | Never run supplied code on a machine that holds anything of value. Read it, or run it in a disposable machine with nothing mounted |
| **The deepfaked call** | A video call with a convincing face and voice of someone you know, asking you to install something or approve access | Seeing a face lowers guard | Verify through a second channel you already had (a known number, a message in an existing thread) before acting |
| **The deadline** | "We need this in 30 minutes", "the account will be locked" | Pressure stops you checking | Treat urgency as a signal of attack. A real deadline survives a five-minute check |
| **The fake update** | "Your conferencing app needs an update to join" during or before a call, often a script to paste | You want the call to work | Update only from the app's own updater or official site, never at a participant's prompting, never mid-call |
| **The unknown extension** | An editor extension, plugin or skill from a publisher you do not know | Extensions and plugins run with your privileges | Install only from sources you can read and trust; check the publisher |
| **The invented package** | An assistant suggests a package name that does not exist, and an attacker has registered it | Assistants can make up plausible names ("slopsquatting") | Check every new package on the official registry before installing; refuse unfamiliar ones without provenance |
| **"Signed" means safe** | A tool is signed or notarised by its platform | It looks vetted | Signing is a signal, not proof. Allowing only known applications is the real control |

## Habits that cover most of them

- **Separate machines or containers for untrusted code.** Your everyday computer holds your tokens,
  keys and sessions; untrusted code does not belong there
  ([Containers for unattended agent runs](containers-for-unattended-agent-runs.md)).
- **No installs under time pressure.** Say "I'll do it after the call."
- **A second channel for any unusual request,** even from someone you know.
- **Keep the operating system on its current release,** and never switch off its protections
  "temporarily".
- **Tell your assistant the same rules.** It should refuse unfamiliar packages without provenance and
  never invent package names ([A personal guardrail file](a-personal-guardrail-file.md)).

## Five questions before you run or install anything

Ask them yourself, and ask your assistant to ask them when it proposes an install:

1. **Who asked for this, and did I start the conversation?** An unsolicited request is a reason to
   slow down.
2. **Why now?** If the answer is "because they said it was urgent", wait.
3. **Where does it come from?** The official registry, the vendor's own site, a publisher you know,
   or a link someone sent?
4. **What can it reach on this machine?** Tokens, keys, your browser's signed-in sessions, saved payment details?
   If the answer is "everything", run it somewhere else or not at all.
5. **Can I confirm through a channel I already trusted** before this conversation began?

If any answer is uncomfortable, the safe move costs you a few minutes: decline, verify, come back.

## If you think you were caught

1. Disconnect the computer from the network.
2. From another device, change passwords and revoke tokens and keys the computer held, starting with
   your code host, your cloud accounts and your password manager.
3. If it is a work computer, tell your employer's security contact at once and do not wipe anything:
   they need the evidence.
4. Write down what you ran, when, and at whose prompting.

## Related

- [Prompt injection: the tells and what to do](prompt-injection-tells-and-responses.md)
- [A personal guardrail file](a-personal-guardrail-file.md)
- [Containers for unattended agent runs](containers-for-unattended-agent-runs.md)
- [Keep passwords and tokens out of the chat](../../web-building/accounts-and-tools/keep-secrets-out-of-the-chat.md)
- [Five habits for your first week with AI](../../ai-fundamentals/how-assistants-work/five-habits-for-your-first-week-with-ai.md)
