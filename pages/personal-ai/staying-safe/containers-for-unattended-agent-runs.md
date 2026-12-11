---
title: Containers for unattended agent runs
summary: Run risky or unattended agent sessions in a disposable container. Relax only the controls that protect the computer; never relax secrets, configuration protection or the untrusted-input stance, because what you mount and the tokens inside are the real blast radius.
type: guide
level: 3
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
tags: [security, containers, autonomy]
---

# Containers for unattended agent runs

When an agent runs on its own for a long time, or on code you do not trust, run it in a **disposable
container**: a sealed, throwaway Linux environment on your computer that sees only the folders you hand
it. Inside, you can let the agent act without approving every step, because a mistake damages only the
container. But **isolation protects the host, not the agent's reasoning**: whatever you mount and
whatever tokens are inside can still be stolen or misused. So relax the controls that protect the
machine, never the ones that protect secrets.

## You need

- A container tool installed (Docker is a widely used one) and an agent that runs in a terminal.
- A project folder that holds only what the job needs.
- A short-lived, narrowly scoped token for any service the agent must reach
  ([Keep passwords and tokens out of the chat](../../web-building/accounts-and-tools/keep-secrets-out-of-the-chat.md)).

## What to relax, what to keep

| Control | In the container | Why |
|---|---|---|
| Approving each step (the modes that let an agent act without asking) | May be relaxed | A wrong step damages only a throwaway environment |
| Your own allow rules and hooks | May be added | It is your sandbox |
| Rules protecting the host's system files and startup locations | Drop them, they do nothing inside Linux | The container has no such places to protect |
| Never print or store secrets | **Keep** | A token in a log is stolen wherever the log lives |
| Deny reading secret files (`.env`, keys, credential folders) | **Keep** | The mounted folders may hold some |
| Deny writing tool or editor configuration from outside content | **Keep** | The route by which injected text becomes running code |
| Outside content is data | **Keep** | The agent's reasoning is not sandboxed |
| No unfamiliar installs without provenance | **Keep** | A disposable container is exactly what a supply-chain attack looks for |
| Deny wiping the home folder, force-push, hard reset, opening network shells to elsewhere | **Keep** | They reach beyond the container through git and the network |
| Pinned agent version, no self-updating | **Keep** | The image should be reproducible |

## Steps

1. **Decide what the job needs.** One project folder, one token, the network destinations it must
   reach. Write them down. Check: nothing on the list is "my whole home folder" or "my SSH keys".
2. **Mount only that folder.** Never your home folder, never `~/.ssh`, never your cloud credentials.
   A mounted home plus the tokens in it is the whole blast radius.
3. **Give it a scoped, short-lived token** for the one service it needs, created by you in your own
   terminal, and revoke it after the run. Prefer a token that can only read, or only write to one
   repository.
4. **Put the guardrails inside the image,** owned by the system, not by the agent's user, so the agent
   cannot edit them. Keep the instruction file self-contained, with no references to files outside
   the container, so everything it needs is inside. Start from your
   [personal guardrail file](a-personal-guardrail-file.md) and remove only the host-specific rules.
5. **Pin the agent's version** in the image and turn off self-updating.
6. **Run, then review before anything leaves.** Let the agent work on a branch. When it stops, read the
   changes yourself before merging or deploying. The container made the run safe; it did not make the
   result right.
7. **Throw it away.** Remove the container, revoke the token.

> Say to your assistant: "Set up a disposable container for this job. Mount only this project folder,
> keep the secret-file, configuration and install rules on, pin your version, and tell me which token
> it needs so I can create it myself."

## You are done when

- The container sees one folder and holds one short-lived token.
- A negative test inside it (try to read a dummy `.env`, try to write the tool's configuration) is
  refused.

## If it goes wrong

- **The agent needs a file outside the folder.** Copy that one file in. Do not widen the mount.
- **It needs more permissions than the token gives.** Stop and decide in daylight; do not hand it your
  own long-lived token.
- **Something in the run looked like a tell** ([Prompt injection](prompt-injection-tells-and-responses.md)).
  Revoke the token at once, keep the container for inspection, and read what it changed.

## Related

- [A personal guardrail file](a-personal-guardrail-file.md)
- [Social engineering aimed at people who build with AI](social-engineering-aimed-at-builders.md)
- The delegation brief: hand over work with a stop point (for members; not open yet)
- Build the loop, not the prompt (for members; not open yet)
- [An agent is a model plus code](../../ai-fundamentals/how-assistants-work/an-agent-is-a-model-plus-code.md)
