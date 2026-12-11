---
title: How wiki pages link, and why the index is read first
summary: An assistant answers best when it reads the index of all pages first, then follows ordinary links between short pages that each answer one question and keep each fact in one place.
type: concept
level: 1
audience: any
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
tags: [llm-wiki, links, index, page-design, foundation]
---

# How wiki pages link, and why the index is read first

An assistant finds its way round a wiki the way a person finds their way round a library: catalogue
first, then the shelf, then the references in each book. The index lists every page with a one-line
summary, so reading it first tells the assistant what exists before it guesses. Links between pages then
carry it from the page it found to the pages it needs next.

## Why the index comes first

The index (`index.md`) is one file with a line for every page: a link and a summary of what the page
says. In Karpathy's LLM wiki note (see [The LLM wiki pattern](the-llm-wiki-pattern.md)) it is updated on
every new source and read first when answering a question.

Reading it first does three things:

- **It stops guessing.** Without it, the assistant searches for words it expects to find and misses the
  page that uses different words. The summaries let it choose by meaning.
- **It shows gaps.** If no line in the index covers the question, the base does not answer it, and the
  assistant can say so instead of filling the gap from memory.
- **It is cheap.** One file of short lines is quick to read. In his note, an index alone is enough for a
  base of roughly a hundred sources and a few hundred pages, without any search machinery.

For what to do when the base outgrows that, see
When the index is no longer enough: adding search to a wiki (for members; not open yet).

## How pages should be cut

The index only works if each line points to something definite. Our practice, which this knowledge base
follows:

- **One page answers one question.** If a title needs "and", it is probably two pages. A page that
  answers one question is easy to summarise in one line, easy to find and easy to keep correct.
- **A distinct title.** Titles are what the index shows and what a search ranks highest. "Overview" or
  "Notes" tells nobody anything.
- **One home per fact.** A fact is written on one page; every other page that needs it links there. When
  the fact changes, one page changes, and nothing is left saying the old thing.
- **A page stands alone.** It says what the reader must already have ("a folder with your notes in it"),
  not "after step 3 of the other page", so a reader who arrives from a search can start there.

## How pages link

Our practice for links:

- **Ordinary relative markdown links,** such as `[The three jobs](ingest-query-and-lint.md)`. They work
  in any editor, on GitHub, in a notes app that reads markdown, and for any assistant that can open
  files. Special link styles that only one app understands lock the wiki to that app.
- **Link the first mention** of anything that has its own page. Not every mention: a page full of links
  is as hard to follow as one with none.
- **End every page with related links:** three to six pages the reader most likely wants next, at least
  one outside the page's own folder. This is what turns a list of pages into a web.
- **Every page is listed on its folder's index.** A page that no index lists cannot be found, by a person
  or an assistant. In this knowledge base each topic folder's index is a ladder: the topic's pages in
  order from entry level to expert.

## What the assistant does with this

When you ask a question of a base built this way, a good assistant:

1. Reads the index, and picks the pages whose titles and summaries fit.
2. Reads those pages in full, and follows their links where they lead somewhere relevant.
3. Answers, naming the pages it used, and says plainly what the base does not cover.

The step-by-step version for your own base is
[Ask your knowledge base, and keep the good answers](../../personal-ai/personal-knowledge-base/ask-your-knowledge-base-and-keep-the-answer.md).

## Keeping the links true

Links break when pages are renamed, moved or split. The fix is a rule plus a check: a rename is done
together with fixing every link to it, and a small script that tries every link catches the ones that
were missed. Pages that nothing links to are the other thing to look for. Both are part of the lint job
in [Ingest, query, lint: the three jobs that keep a wiki alive](ingest-query-and-lint.md).

## Related

- [The LLM wiki pattern: a knowledge base your assistant keeps](the-llm-wiki-pattern.md)
- [Ingest, query, lint: the three jobs that keep a wiki alive](ingest-query-and-lint.md)
- Labels instead of folders: one page, many kinds of reader (for members; not open yet)
- [A starter schema to copy into your knowledge base](../../personal-ai/personal-knowledge-base/a-starter-schema-to-copy.md)
- [How this knowledge base is organised: levels, set-up sizes and sharing](../../start/using-this-knowledge-base/how-this-knowledge-base-is-organised.md)
