---
title: "Retrieval: getting the right page to the answer"
summary: "How an assistant finds the right page in a knowledge base before it answers, why that gets harder as the base grows, and how to tell what has gone wrong when the answer is wrong."
type: index
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-11
tags: [retrieval, search, knowledge-base]
---

# Retrieval: getting the right page to the answer

Retrieval is the step between a question and an answer: finding the pages the assistant should read before
it replies. In a small base the assistant can read the index and pick; in a large one, a search does the
picking, and most wrong answers start there rather than in the model. A wrong answer usually means either
the answer was not in what was found, or the right page was never found at all, and the two need different
fixes. Start with When the index is no longer enough: adding search to a wiki (for members; not open yet).

## The ladder

| Level | Page | What it answers | Open to |
|---|---|---|---|
| 3 | Answerability and rankability: two retrieval failures, two fixes (for members; not open yet) | The two ways retrieval fails, how each shows, why one cannot see the other | members (not open yet) |
| 3 | Enumeration questions need computation, not retrieval (for members; not open yet) | Why "which" and "how many" questions get confident partial answers, and what to do | members (not open yet) |
| 3 | Defence in depth for "I do not know" (for members; not open yet) | Four layers for honest refusal, and refusals that say what can be done | members (not open yet) |
| 3 | Context budgets that do not starve the answer (for members; not open yet) | Per-page and total caps, fair shares, truncation markers | members (not open yet) |
| 3 | Do not route a question to one knowledge base (for members; not open yet) | Search every permitted base and rerank; classify shape, not destination | members (not open yet) |
| 3 | Ingestion is upstream of ranking (for members; not open yet) | Checking that bodies were indexed; discarded extractions and cached failures | members (not open yet) |
| 4 | Why search breaks as a knowledge base grows (for members; not open yet) | Score resolution, tie bands, generated tags, tie-breaks, reranking, what to protect | members (not open yet) |
| 4 | Measure retrieval honestly: the owners' questions first (for members; not open yet) | Owners' questions, two expectations per question, the regression set, five reversals | members (not open yet) |

Pages marked "members (not open yet)" will open to people who sign up; sign-up is not open yet.

## Further, by arrangement

- For one person: how to tell why an answer from your own notes was wrong (missing, mis-picked, cut off or
  misread), and the fix for each.
- A measured case of search on a base of a couple of thousand pages: what broke, what fixed it, and why
  no score could make the assistant say "I do not know".

How to ask: [What else is on offer, and how to ask](../../about/wujiland/what-else-is-on-offer.md).
