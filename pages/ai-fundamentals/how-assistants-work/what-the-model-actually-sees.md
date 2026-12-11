---
title: What the model actually sees
summary: Your message is the smallest part of what a model reads. The stack it rebuilds every turn, from training to your prompt, and why a bad answer is usually fixed one layer up, not by rewording.
type: concept
level: 2
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://code.claude.com/docs/en/memory
  - https://agents.md/
tags: [fundamentals, context, debugging]
---

# What the model actually sees

Every time you send a message, the assistant rebuilds everything the model will read and sends it
again in full: the vendor's instructions, any organisation instructions, your project's instruction
files, the tools it may use, the whole conversation so far, and finally your message. Your message is
often the smallest part. When an answer is off, the fault is usually in a layer above your message,
so check the stack before rewriting the prompt.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## The stack, broadest to narrowest

**Fixed when the model was trained:**

0. **Training.** General knowledge and reasoning. It knows nothing about you, your work, this
   conversation or today's date.

**Rebuilt fresh on every turn:**

1. **The vendor's system prompt.** The baseline instructions the product gives the model. It differs
   between products (the chat app, the coding agent) and changes between releases.
2. **Organisation instructions.** Where an administrator has set them, they apply to everyone and
   outrank personal preferences.
3. **Project files.** Instruction files in the folder or project, such as `CLAUDE.md` (read by Claude
   Code) or `AGENTS.md` (an open format many coding agents read), layered from the broadest folder to
   the narrowest
   ([Instruction files are context, not enforcement](instruction-files-are-context-not-enforcement.md)).
4. **Tools and skills available this turn.** Only what is actually connected. Nothing is assumed;
   nothing extra appears.
5. **The conversation so far,** sent again in full. Outside this, the model has no memory of you
   unless a memory feature puts notes into one of the layers above.
6. **Your prompt,** the message you have typed.

## Debug the stack before the sentence

| Symptom | Look first at |
|---|---|
| It ignores a rule you are sure you wrote down | Layer 3: is the instruction file where the tool looks, current, and short enough to be read with care? |
| It says it cannot reach a system you connected | Layer 4: is the tool really connected in *this* session? |
| It contradicts something you agreed an hour ago | Layer 5: the conversation is too long; start fresh with a summary |
| It behaves differently in the chat app and the coding agent | Layer 1: different products, different baselines |
| It refuses or reshapes things your colleagues' copy does not | Layer 2: an organisation setting you cannot see |
| It does not know about last month | Layer 0: training has a cut-off; give it the source |

Rewording the prompt fixes only layer 6. Most persistent problems live higher up.

## The context window, and why long chats decay

The **context window** is how much text the model can hold in view at once: your messages, its
replies, files and tool results. All of it is re-read on every turn. It is finite, and quality falls
well before the hard limit, because the model wades through more each time. Long chats start to
contradict themselves and miss details.

Habits that follow:

- **One task per chat.** Switching topic means a new chat.
- **Put recurring background somewhere persistent** (a project, an instruction file) instead of
  pasting it again.
- **Use the tool's context commands** where it has them. Many coding agents offer ways to summarise
  older turns and keep going, to start fresh on a new topic, to step back out of a wrong path, and to
  see what is using the room. The tool's help lists its own.
- **Send very wide jobs to sub-agents.** Work across hundreds of files can be split among helper agents
  so the intermediate results never fill your own window.
- **Keep durable decisions in a file,** not in a chat that will end. For long projects, a short handoff
  note lets a fresh session start where the last one stopped.

## What is not known

How a model weighs each layer inside itself varies by version and is not published in detail. Treat
any confident claim about it, including a model's own description of itself, as unverified unless the
vendor states it.

## Related

- [How a reply happens: the turn loop](how-a-reply-happens.md)
- [Instruction files are context, not enforcement](instruction-files-are-context-not-enforcement.md)
- [Prompting current models: say what done looks like](prompting-current-models.md)
- [How wiki pages link, and why the index is read first](../../knowledge-systems/llm-wiki/how-pages-link-and-why-the-index-comes-first.md)
