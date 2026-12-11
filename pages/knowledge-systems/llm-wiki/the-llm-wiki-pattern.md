---
title: "The LLM wiki pattern: a knowledge base your assistant keeps"
summary: An LLM wiki is a set of linked pages that an AI assistant writes and keeps current from sources you give it, so knowledge is written once and kept, not rediscovered on every question.
type: concept
level: 1
audience: any
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
tags: [llm-wiki, knowledge-base, pattern, foundation]
---

# The LLM wiki pattern: a knowledge base your assistant keeps

An LLM wiki is a folder of linked pages that an AI assistant writes and keeps up to date for you. You
choose what goes in and ask the questions; the assistant reads each new source, works it into the pages,
and keeps the links, the summaries and the record. Knowledge is written once and then kept, instead of
being worked out again from raw documents every time you ask.

## Where the idea comes from

The pattern was described by Andrej Karpathy in a note called "LLM Wiki", published as a GitHub
gist in April 2026 (listed under sources). He wrote it as an "idea file": something you paste to an
assistant so that it builds a version of the wiki with you. The note is deliberately general. The folder
layout, the page formats and the tools are left to you and your subject.

An LLM is a large language model, the kind of AI behind assistants such as Claude, ChatGPT and Gemini.
"Wiki" here means a set of pages that link to each other, written in markdown (plain text with a few
marks for headings, lists and links).

## The three parts

| Part | What it holds | Who writes it |
|---|---|---|
| **Sources** | The raw material: articles, papers, notes, transcripts, data | Nobody, once captured. The assistant reads them and never edits them. |
| **Pages** | The wiki: summaries, pages about one thing, comparisons, an overview | The assistant. You read them, and you can correct them. |
| **Schema** | One file of rules: the folder layout, how a page is shaped, the steps for each job | You and the assistant, together, over time |

The schema is what turns a helpful assistant into a disciplined keeper. Without it, each conversation
starts from nothing and every page comes out a little different. With it, the assistant follows the same
rules every time. Karpathy gives `CLAUDE.md` or `AGENTS.md` as examples of the file that holds it.

## The two special files

- **The index** (`index.md`) lists every page with a link and a one-line summary. The assistant updates
  it on every change and **reads it first** when answering a question. See
  [How wiki pages link, and why the index is read first](how-pages-link-and-why-the-index-comes-first.md).
- **The log** (`log.md`) is a dated record of everything done to the wiki, added at the bottom and never
  rewritten. Each entry starts the same way, for example `## [2026-12-04] ingest | A title`, so the last
  few entries can be found with a simple search.

## The three jobs

- **Ingest:** a new source arrives; the assistant writes or updates every page it touches, then the
  index and the log. One source can touch ten or more pages.
- **Query:** you ask; the assistant finds the pages, answers with references to them, and files a good
  answer back as a new page.
- **Lint:** a regular health check for contradictions, stale claims, pages nothing links to, and links
  that should exist.

Each is explained in [Ingest, query, lint: the three jobs that keep a wiki alive](ingest-query-and-lint.md).

## Why it works

The hard part of a knowledge base is not reading or thinking. It is upkeep. People give up on wikis
because updating fifteen pages after every new fact costs more than the wiki gives back. An assistant
does not tire of that work, so the cost of upkeep falls close to nothing and the wiki keeps growing in
value. Karpathy links the idea to Vannevar Bush's Memex, a 1945 vision of a personal store of linked
records. The comparison with searching raw documents is on its own page:
[Why a kept wiki beats searching raw documents](why-a-kept-wiki-beats-searching-raw-documents.md).

## What it is good for

His note lists personal tracking (goals, health, a journal), deep research on one subject, reading a book
chapter by chapter, a team wiki fed by meetings and chat, competitive analysis, due diligence, trip
planning, course notes and hobbies.

## How this knowledge base applies it

This knowledge base is itself an LLM wiki, and it adds some practice of our own on top of the note:
one page answers one question; each fact has one home and other pages link to it; every page is listed
on its folder's index and ends with related links; links are ordinary relative markdown links, so any
tool and any assistant can follow them; unknowns are marked, not guessed. These are explained across the
pages of this topic. If you want one for yourself, start with
[Set up a personal knowledge base](../../personal-ai/personal-knowledge-base/set-up-a-personal-knowledge-base.md).

## Two honest criticisms

People who read the note raised two points worth keeping in mind. A wiki that summarises its sources can
drop a specific detail that searching the source itself would have found, which is one reason the sources
are kept unedited beside the pages. And it is fair to ask whether the pages are written for a person to
read or as memory for the assistant. Our answer is both, which is why pages here are written in plain words.

## Related

- [Ingest, query, lint: the three jobs that keep a wiki alive](ingest-query-and-lint.md)
- [How wiki pages link, and why the index is read first](how-pages-link-and-why-the-index-comes-first.md)
- [Why a kept wiki beats searching raw documents](why-a-kept-wiki-beats-searching-raw-documents.md)
- [Set up a personal knowledge base](../../personal-ai/personal-knowledge-base/set-up-a-personal-knowledge-base.md)
- [What changes when a team shares a knowledge base](../team-knowledge-base/what-changes-when-a-team-shares-a-knowledge-base.md)
