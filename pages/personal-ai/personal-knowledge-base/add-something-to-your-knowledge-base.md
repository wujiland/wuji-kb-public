---
title: Add something to your knowledge base
summary: How to add an article, a note or a good chat answer to your knowledge base, either at once or by dropping it in the inbox for later, so that your assistant turns it into pages, links them and records the change.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
tags: [knowledge-base, ingest, inbox, habit]
---

# Add something to your knowledge base

To add something, give it to your assistant and ask it to ingest it: the assistant keeps the source
as it is, works what it says into your pages, links them in, updates the index and writes a line in the
log. When you have no time, drop it in the inbox with a note, and ask for the inbox to be processed later.
Either way takes a minute of your time.

## You need

- A knowledge base with a rules file, an index and a log. If you do not have one:
  [Set up a personal knowledge base](set-up-a-personal-knowledge-base.md).
- An assistant that can work with its files.
- Something worth keeping: an article, a PDF, your notes from a meeting or a course, a voice memo you
  have had transcribed, a long answer from a chat.

## What makes a good source

Add what you will come back to: a subject you are learning, a decision and why you made it, a method
that worked, advice you trust. Leave out what you will never look at again. A base with fifty sources you
care about is worth more than one with five hundred you skimmed.

Never add passwords, codes or other people's private details. The rules file says so; see
[A starter schema to copy into your knowledge base](a-starter-schema-to-copy.md).

## Steps

### Now: ingest it straight away

1. **Start the session on the rules.**

   > Say to your assistant: Read AGENTS.md and pages/index.md.

2. **Give it the source and ask for the main points first.**

   > Say to your assistant: Ingest this: [paste the text, attach the file, or give the link]. Before
   > writing, tell me its main points in a few lines and which pages you will change or add.

   You do: read the main points. Say which matter to you, what you disagree with, or what to leave out.
   This is the part only you can do, and it is what makes the pages yours.

3. **Let it write.** The assistant saves the source in `sources/`, updates or writes pages, adds the
   source to each page it informed, links new pages from related ones, updates the index and adds an
   `ingest` entry to the log.

   Check: ask "What did you change?" The answer should name every page, and the last entry in
   `pages/log.md` should say the same.

4. **Look at one page.** Open one changed page and read it. Is it right, in plain words, and does it end
   with related links? If not, say what to fix.

5. **Save.** If your base is a GitHub repository:

   > Say to your assistant: Save this to GitHub.

### Later: drop it in the inbox

When you are busy, capture now and ingest later.

1. **Capture.**

   > Say to your assistant: Put this in the inbox with today's date and a one-line note on why I kept
   > it: [the link or text, and your reason].

   Or create the file yourself in `inbox/`, named like `2026-12-04-short-name.md`, with the link and a
   line of why.

2. **Process the inbox** when you have ten minutes, for example once a week.

   > Say to your assistant: Process the inbox. One item at a time: tell me its main points, then ingest
   > it, then move it to inbox/done.

   Check: `inbox/` is empty apart from `done/`, and the log has one `ingest` entry per item.

## When a source contradicts your pages

This is a feature, not a fault. The rules ask the assistant to keep both positions, each with its
source, and not to overwrite quietly. Read what it wrote. If you know which is right, say so; the page
can then state the answer and keep the other position as a note with its source.

## You are done when

- The source is in `sources/`, unedited.
- Every page it touched names it under `sources`, and new pages are in the index.
- The log has an entry saying what changed.

## If it goes wrong

- **It wrote one long page about the source.** Ask it to apply the rule "one page answers one question"
  and split the page by question, updating the index.
- **It repeated a fact already on another page.** Ask it to keep the fact on one page and link to it from
  the other.
- **It cannot open the link.** Paste the text or save the page as a file and give it that instead.
- **It forgot the index or the log.** Ask it to read `AGENTS.md` again and finish the ingest steps.

The idea behind these steps is in [Ingest, query, lint: the three jobs that keep a wiki alive](../../knowledge-systems/llm-wiki/ingest-query-and-lint.md).

## Related

- [Ask your knowledge base, and keep the good answers](ask-your-knowledge-base-and-keep-the-answer.md)
- A weekly health check for your knowledge base (for members; not open yet)
- [Ingest, query, lint: the three jobs that keep a wiki alive](../../knowledge-systems/llm-wiki/ingest-query-and-lint.md)
- [Why a kept wiki beats searching raw documents](../../knowledge-systems/llm-wiki/why-a-kept-wiki-beats-searching-raw-documents.md)
- [Path: your first knowledge base](../../start/paths/your-first-knowledge-base.md)
