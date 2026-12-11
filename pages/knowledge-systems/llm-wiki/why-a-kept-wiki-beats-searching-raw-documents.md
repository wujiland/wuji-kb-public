---
title: Why a kept wiki beats searching raw documents
summary: Searching raw documents works the answer out again on every question and keeps nothing. A kept wiki does the work once, records contradictions and gets better with every source.
type: concept
level: 1
audience: any
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
tags: [llm-wiki, retrieval, rag, knowledge-base, foundation]
---

# Why a kept wiki beats searching raw documents

Most tools that let an assistant "use your documents" search the raw files at the moment you ask, pull
out a few passages and answer from those. Nothing is learned between questions, so the same work is done
again each time and contradictions between documents stay hidden. A kept wiki does that work once, when
a source arrives, and keeps the result where the next question can use it.

## The usual way: retrieval at question time

The common method is called RAG, retrieval-augmented generation. When you ask a question, a search finds
the chunks of your documents that look most related, and the assistant writes an answer from those chunks.

It is quick to set up, and for a single look-up in a large pile it is often enough. Its limits show when
you rely on it:

- **Nothing accumulates.** Ask the same hard question twice and the assistant does the same reading twice.
  A good answer, once given, is gone.
- **Chunks lose their context.** A passage cut out of a document can miss the sentence before it that
  changes its meaning.
- **Contradictions stay buried.** If two documents disagree, the answer depends on which chunk the search
  happened to rank higher. Nobody is told that they disagree.
- **Connections are never made.** A link between a note from March and an article from June exists only
  if a question happens to pull both up together.

## The kept way: compile once, keep current

In an [LLM wiki](the-llm-wiki-pattern.md), the assistant reads each source when it arrives and works it
into the pages: it updates the page about each thing the source mentions, notes where the source agrees
or disagrees with what is already there, and adds links. The source itself is kept, unedited.

What that changes:

| | Searching raw documents | A kept wiki |
|---|---|---|
| When the reading happens | On every question | Once, when a source arrives |
| What a good answer leaves behind | Nothing | A page, if it is worth keeping |
| A contradiction between sources | Hidden, or decided by chance | Written on the page, with both sources |
| Links between ideas | Made by chance at question time | Made on purpose and kept |
| What you can read yourself | The raw pile | Pages written to be read |
| Gets better over time | No | Yes, with every source and every good answer |

Karpathy's note puts the reason in one line of thought: the expensive part of a knowledge base is upkeep,
and an assistant does upkeep without tiring. Once upkeep is cheap, it is better to do the work at the
time a source arrives than at the time a question is asked.

## What a kept wiki costs

It is not free, and it is fair to say so.

- **Each source takes a little longer to add.** The assistant reads it, decides what changes, and edits
  several pages. That is the point, but it is time.
- **It uses your assistant, and that can cost money.** Each source added and each check is assistant
  work. On a subscription it counts against the plan's usage limits; on an account billed by use, each
  run is charged. The files themselves can be kept free. What each kind of plan costs, and the check to
  make before paying: [Choose an assistant that can build](../../web-building/accounts-and-tools/choose-an-assistant-that-can-build.md).
- **A summary can drop a detail.** A page says what a source means; a specific figure or phrase may not
  make it onto the page. This is why the sources are kept unedited beside the pages: the assistant can
  go back to them when a page is not enough.
- **It needs rules.** Without a schema (the file of rules the assistant follows), pages drift in shape and
  facts get repeated in several places. See
  [A starter schema to copy into your knowledge base](../../personal-ai/personal-knowledge-base/a-starter-schema-to-copy.md).
- **It needs a check now and then.** See
  [Ingest, query, lint: the three jobs that keep a wiki alive](ingest-query-and-lint.md).

## When searching raw documents is the better choice

We recommend a kept wiki for knowledge you come back to: a subject you are learning, your own working
methods, a team's way of doing things. Searching raw documents remains the sensible choice for a large
archive you only dip into now and then, such as years of old correspondence, where compiling everything
would cost more than it returns. The two also combine well: a wiki on top, with its sources searchable
underneath once the base grows large. That step is described in
When the index is no longer enough: adding search to a wiki (for members; not open yet).

## Related

- [The LLM wiki pattern: a knowledge base your assistant keeps](the-llm-wiki-pattern.md)
- [How wiki pages link, and why the index is read first](how-pages-link-and-why-the-index-comes-first.md)
- When the index is no longer enough: adding search to a wiki (for members; not open yet)
- [Ask your knowledge base, and keep the good answers](../../personal-ai/personal-knowledge-base/ask-your-knowledge-base-and-keep-the-answer.md)
- [Set up a personal knowledge base](../../personal-ai/personal-knowledge-base/set-up-a-personal-knowledge-base.md)
