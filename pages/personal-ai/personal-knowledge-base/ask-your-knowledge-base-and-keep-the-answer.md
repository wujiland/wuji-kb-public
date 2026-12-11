---
title: Ask your knowledge base, and keep the good answers
summary: How to ask your assistant a question so it answers from your own pages, names them and says what is missing, and how to file a good answer back so the base grows each time you use it.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
tags: [knowledge-base, query, habit]
---

# Ask your knowledge base, and keep the good answers

Ask your assistant to answer from your knowledge base only, to read its index first, and to name the
pages it used. A good answer says plainly what your base does not cover. When an answer joins several
pages or teaches you something lasting, ask the assistant to save it as a new page: that is how the base
grows from using it, not only from adding to it.

## You need

- A knowledge base with a rules file, an index and some pages. If you do not have one:
  [Set up a personal knowledge base](set-up-a-personal-knowledge-base.md).
- An assistant that can read its files.
- A question you actually have.

## Steps

1. **Start the session on the rules.**

   > Say to your assistant: Read AGENTS.md and pages/index.md.

   The index is the map. Reading it first lets the assistant choose pages by meaning instead of guessing
   words to search for. Why this matters: [How wiki pages link, and why the index is read first](../../knowledge-systems/llm-wiki/how-pages-link-and-why-the-index-comes-first.md).

2. **Ask, and ask for the pages.**

   > Say to your assistant: Using my knowledge base, [your question]? Name the pages you used. Tell me
   > what the knowledge base does not cover, and mark anything you add from general knowledge.

   Check: the answer names your pages by file. Open one and see that it says what the answer claims.

3. **Push on the gaps.** If the answer says something is not covered, you have three choices:
   - leave it, if it does not matter;
   - add a source that covers it: [Add something to your knowledge base](add-something-to-your-knowledge-base.md);
   - accept the assistant's general knowledge for now, marked as such.

4. **Keep the good answer.** An answer is worth keeping when it joins several pages into something new,
   compares options, or settles a question you will ask again.

   > Say to your assistant: Save that answer as a page, following the rules. Link it from the pages it
   > drew on, add it to the index, and log it as a query.

   Check: a new page in `pages/`, a new line in the index, a `query` entry at the bottom of the log.

5. **Save.** If your base is a GitHub repository, ask the assistant to save the change to GitHub.

## Questions that work well

| Kind of question | Example |
|---|---|
| What do I know about | "What does my base say about negotiating a pay rise?" |
| Compare | "Compare the three note-taking methods I have pages on, as a table." |
| Decide | "From my pages, what did I decide about the house move, and why?" |
| Plan | "Using my course notes, make me a revision plan for next week." |
| Find the gaps | "What would I need to add to answer questions about X well?" |

An answer need not be prose. Tables, lists, a short plan or an outline for slides are all fair requests.

## Answer from the base, not from memory

Assistants know a great deal in general, and will fill a gap from memory without saying so unless asked
not to. That is why the request in step 2 asks for unknowns to be named and general knowledge to be
marked. The rules file in [A starter schema to copy into your knowledge base](a-starter-schema-to-copy.md)
says the same, so the assistant does it even when you forget to ask.

## You are done when

- You have an answer that names the pages it came from.
- You know what your base does not cover on that question.
- A good answer is saved as a page, in the index, and in the log.

## If it goes wrong

- **The answer names no pages.** Ask: "Which pages did you use?" If none, the base may not cover the
  question, or the assistant did not read the index. Ask it to read `pages/index.md` and try again.
- **It used the wrong pages.** The titles or summaries may be unclear. Ask the assistant to improve the
  summaries of the pages involved, so the index tells them apart.
- **The answer contradicts a page.** Ask which is right and why. If the page is wrong, have it corrected
  with its source.
- **The index is long and answers keep missing pages.** See
  When the index is no longer enough: adding search to a wiki (for members; not open yet).

## Related

- [Add something to your knowledge base](add-something-to-your-knowledge-base.md)
- Connect other assistants to your knowledge base (for members; not open yet)
- [Ingest, query, lint: the three jobs that keep a wiki alive](../../knowledge-systems/llm-wiki/ingest-query-and-lint.md)
- [Why a kept wiki beats searching raw documents](../../knowledge-systems/llm-wiki/why-a-kept-wiki-beats-searching-raw-documents.md)
- A weekly health check for your knowledge base (for members; not open yet)
