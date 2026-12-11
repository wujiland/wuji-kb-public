---
title: A starter schema to copy into your knowledge base
summary: A complete AGENTS.md for a personal knowledge base, ready to copy unchanged. It tells your assistant the three parts, the folders, how pages are written, the index and log, the three jobs, and what never goes in.
type: reference
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
tags: [knowledge-base, schema, agents-md, template]
---

# A starter schema to copy into your knowledge base

The schema is the one file of rules your assistant reads before it touches your knowledge base. It is
what makes the assistant a careful keeper instead of a helpful stranger who starts from nothing each
time. Copy the file below into the top folder of your base as `AGENTS.md`; it works unchanged, and you
can adjust it later as you learn what you need.

## How to use it

- Save it as `AGENTS.md` at the top of your knowledge base folder. Many assistants that work with files
  look for a file of that name.
- If you use Claude Code, also create a `CLAUDE.md` beside it containing one line:
  `Read AGENTS.md in this folder and follow it.` Claude Code looks for `CLAUDE.md`, and the one line keeps
  a single set of rules.
- If your assistant does not read files by itself (a chat assistant, for example), paste the file at the
  start of the conversation, or put it in the project's instructions.
- Change it only on purpose, and record the change in the log as a `restructure` entry. The rules are
  yours; the assistant follows them.

The whole set-up, step by step, is in [Set up a personal knowledge base](set-up-a-personal-knowledge-base.md).

## The file

````markdown
# AGENTS.md: the rules for this knowledge base

You keep this knowledge base for me. At the start of every session, read this file in full, then
`pages/index.md`. Follow these rules every time. If a rule does not cover something, ask me.

## What this is
A personal knowledge base in the LLM wiki pattern. I collect sources and ask questions. You write
and keep the pages, so that knowledge is written once and kept current, not worked out again each time.

## The three parts, and the inbox
- `sources/`: raw material as captured. Read it. Never edit, shorten or delete it.
- `pages/`: the wiki. You write and keep these pages. I read them and may correct them.
- `AGENTS.md` (this file): the rules. Change it only when I agree.
- `inbox/`: quick captures waiting to be added. Not part of the wiki. Processed items go to `inbox/done/`.

## Pages
- One page answers one question. If a title needs "and", make two pages.
- Give every page a distinct title. The file name is the title in lowercase words joined by hyphens,
  ending in `.md`.
- Aim for about 100 lines. Past 200, split the page by question.
- One home per fact: write a fact on one page, and link to that page from the others.
- Plain words, short sentences. Write for me reading it a year from now.
- Links are relative markdown links with the file name, such as `[Title](other-page.md)`. Use no
  other link style. Link the first mention of anything that has its own page.
- End every page with a `## Related` section of two to five links.
- Mark what is not known: `<TBD>` when unknown, `<TBC>` when likely but not confirmed. Never state a
  guess as fact.
- Do not store what goes stale fast, such as prices or timetables. Store where to look it up.
- Start with pages directly in `pages/`. When five or more pages share a subject, move them into
  `pages/<subject>/` with an `index.md` of their own, fix every link, and log it as `restructure`.

## Front matter
Every page starts with exactly these labels between two `---` lines:

    ---
    title: The page title
    summary: One or two sentences saying what the page answers.
    updated: 2026-12-04
    sources:
      - sources/2026-12-04-short-name.md
    tags: [lowercase, words]
    ---

`updated` is the date of the last change of substance. `sources` lists every source the page drew
on, and only grows. Use no other labels unless I agree. `pages/index.md` and `pages/log.md` are not
pages: they have no front matter.

## The index: pages/index.md
One line per page, `- [Title](path.md): summary`, grouped under a heading per subject. Change it in
the same step as any page you add, rename or remove. Read it first before answering any question.

## The log: pages/log.md
Add new entries at the bottom. Never change an old entry. Each entry has this shape:

    ## [YYYY-MM-DD] ingest | Title
    What changed: pages added, pages updated, anything left open.

The word after the date is one of: ingest, query, lint, restructure. `restructure` covers moves,
renames, splits, merges and changes to this file.

## Ingest: when I give you a source, or ask you to process the inbox
1. Check it belongs here (see "Never in here"). If unsure, ask me.
2. Save it in `sources/` as `YYYY-MM-DD-short-name.md` (a PDF or other file keeps its own ending), or
   note its link if it cannot be saved.
3. Read `pages/index.md` and find the pages it touches.
4. Tell me its main points in a few lines, and which pages you will change or add.
5. Write. Add the source to each page's `sources`. If it contradicts a page, keep both positions,
   each with its source.
6. Link each new page from the pages a reader would come from. Update the index.
7. Add an `ingest` log entry. Move a processed inbox item to `inbox/done/`.

## Query: when I ask a question
1. Read `pages/index.md` first. Then read the pages that fit, in full, and follow their links.
2. Answer, naming the pages you used.
3. Say plainly what the knowledge base does not cover. If you add general knowledge, say so.
4. If the answer is worth keeping, offer to save it as a page. If I agree, write it by ingest steps 5
   and 6, with the sources of the pages it drew on in its `sources`, then add a `query` log entry.

## Lint: when I ask for a health check
1. Check that every link points to a file that exists, every page is in the index, and every page
   has the front matter above.
2. Read for pages that contradict each other, claims that may be stale, facts stated twice, missing
   links, pages to split or merge, and `<TBD>` marks that can now be closed.
3. Fix what is clear. List the rest for me.
4. Add a `lint` log entry, even when nothing was wrong.

## Never in here
- Passwords, PINs, tokens, keys or recovery codes. They belong in a password manager. If I paste
  one, tell me, and do not save it anywhere.
- Other people's private details: their health, money, addresses or anything told in confidence.
- Never ask me for a password or a token in the chat.

## Saving
If this folder is a git repository, finish each job by saving the change with a short message
saying what changed (a commit), and sending it to GitHub (a push).
````

## Why each part is there

| Part of the file | Why |
|---|---|
| Read this file, then the index | Every session starts from the same rules and the same map. See [How wiki pages link, and why the index is read first](../../knowledge-systems/llm-wiki/how-pages-link-and-why-the-index-comes-first.md). |
| Sources never edited | A summary can drop a detail; the unedited source is always there to go back to. |
| One page, one question; one home per fact | Pages stay short, findable and consistent. |
| Five labels only | Enough to find and date a page. Add more when a real need appears; see Labels instead of folders: one page, many kinds of reader (for members; not open yet). |
| Fixed log shape | The recent history can be read with one search. |
| Ingest, query, lint as steps | The same job is done the same way every time. See [Ingest, query, lint: the three jobs that keep a wiki alive](../../knowledge-systems/llm-wiki/ingest-query-and-lint.md). |
| Never in here | A knowledge base gets copied, synced and shared. Secrets never belong in one. |

## Related

- [Set up a personal knowledge base](set-up-a-personal-knowledge-base.md)
- [Add something to your knowledge base](add-something-to-your-knowledge-base.md)
- [Ask your knowledge base, and keep the good answers](ask-your-knowledge-base-and-keep-the-answer.md)
- [The LLM wiki pattern: a knowledge base your assistant keeps](../../knowledge-systems/llm-wiki/the-llm-wiki-pattern.md)
- [Keep passwords and tokens out of the chat](../../web-building/accounts-and-tools/keep-secrets-out-of-the-chat.md)
