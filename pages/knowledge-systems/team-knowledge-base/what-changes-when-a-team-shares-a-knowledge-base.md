---
title: What changes when a team shares a knowledge base
summary: A team's knowledge base is a personal one plus five things sharing adds. Several writers, readers with different rights, several assistants, knowledge arriving from meetings and chat, and wrong pages that now mislead everyone.
type: concept
level: 1
audience: team
pillar: none
stage: 2
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
tags: [knowledge-base, team, sharing, ownership, review, foundation]
---

# What changes when a team shares a knowledge base

A team's knowledge base works the same way as one person's: raw sources, pages an assistant keeps, and a
schema that tells the assistant how. What sharing adds is five things: more than one writer, more than one
kind of reader, several assistants, knowledge that arrives by talking, and higher stakes when a page is
wrong. Each one needs a small rule, and this page says which. Karpathy's note on the LLM wiki lists a team
wiki fed by meetings and chat among its uses; the five additions and their rules are our practice.

This page builds on [Set up a personal knowledge base](../../personal-ai/personal-knowledge-base/set-up-a-personal-knowledge-base.md)
and [The LLM wiki pattern](../llm-wiki/the-llm-wiki-pattern.md). Everything there still holds. Read those
first if the three parts (sources, pages, schema) are new to you.

## What stays the same

- The three parts and the two special files: the index, read first, and the log, written to at the end.
- The three jobs: ingest (a source becomes pages), query (answer from the pages) and lint (a health check).
  See [Ingest, query, lint](../llm-wiki/ingest-query-and-lint.md).
- One page answers one question, and each fact has one home.
- Passwords and tokens never go in, at any size.

## 1. More than one writer

When one person writes, nobody else's page gets changed by surprise. With five writers, two people can
change the same page in opposite directions, and a page can change with nobody noticing.

What it needs:
- **An owner for each part of the base.** An owner is the person who answers for a page being right and
  current. Not the only person who may edit it; the one who says yes or no.
- **Changes proposed, then reviewed.** A change is offered as a proposal that a second person looks at
  before it joins the base. In GitHub this is a pull request: a set of changes put forward for review.
- **A check that runs on every change.** The same lint the person ran by hand now runs by itself on every
  proposal, so nobody has to remember.

Detail: Who owns a page, and who reviews a change (for members; not open yet).

## 2. More than one reader, with different rights

A personal base has one reader. A team's has several, and not all of them should see everything: a salary
note, a client's details or a draft reorganisation may belong to two people, not ten.

What it needs:
- A simple default: **everything in the base is for the whole team.**
- Anything narrower lives somewhere with its own walls, not in a folder with a warning in its name.
- A list of what never goes in at all.

Detail: Who may read what in a shared knowledge base (for members; not open yet).

## 3. Several assistants in several hands

One person's assistant learns that person's habits. A team has one assistant per person, perhaps from
different vendors, each starting fresh. Left alone they will file the same thing in three places and name
it three ways.

What it needs: **a schema strict enough that every assistant keeps the base the same way.** The schema is
the rules file the assistant reads first (often called `AGENTS.md`). For a team it adds the folder each
subject goes in, how a page is named, the labels on every page, and the team's rules on owners and review.
A rule that matters is written there, not agreed in a meeting and forgotten.

## 4. Knowledge arrives by talking, not only by reading

One person mostly adds what they read. A team learns most of what it knows in meetings, in chat threads and
in answers given to a customer. That knowledge is lost unless someone captures it.

What it needs:
- **An inbox:** a folder where anyone drops a rough capture (a decision from a meeting, a pasted thread, a
  link with a line on why it matters) without worrying about where it belongs.
- **A habit:** someone, often by rota, asks their assistant once a week to turn the inbox into pages.
- A meeting that decides something ends with one person saying "that goes in the base", and doing it.

## 5. One wrong page now misleads everyone

When one person's page is wrong, one person is misled. When a team's page is wrong, every assistant on the
team repeats it, confidently, to everyone who asks.

What it needs:
- **Sources on every page,** so a reader can check a claim.
- **A "last checked" date** (the `updated` label) and a habit of reviewing pages that have not been looked at
  in months.
- A plain way to flag a page as doubtful, and an owner who answers for it.

## What a team does not need yet

Access groups, approval chains, an audit trail and a registry of bases belong to an organisation of many
teams. If you are one team, leave them out; they add work before they add value. When you get there, see
[From one team's knowledge base to many](from-one-team-to-many.md).

## Related

- [Set up a team knowledge base](set-up-a-team-knowledge-base.md)
- Who owns a page, and who reviews a change (for members; not open yet)
- [Set up a personal knowledge base](../../personal-ai/personal-knowledge-base/set-up-a-personal-knowledge-base.md)
- [The LLM wiki pattern: a knowledge base your assistant keeps](../llm-wiki/the-llm-wiki-pattern.md)
- [Path: a knowledge base for your team](../../start/paths/a-knowledge-base-for-your-team.md)
