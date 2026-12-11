---
title: Which changes go straight to the main branch
summary: Sending every change through an issue, a brief, a build, a review and a pull request makes a one-line fix cost hours. Write down which kinds of change go direct, mark them in the commit subject, keep the pull request for product code and anything that guards, and count the reverts.
type: guide
level: 1
audience: personal
pillar: [product-engineering]
sector: any
exposure: public
updated: 2026-12-10
tags: [build-method, git, pull-requests, review, getting-started, from-practice]
---

# Which changes go straight to the main branch

A pull request with a review is the right path for code that people rely on. It is the wrong path for a
typing error in a document. When you build with agents it is tempting to send everything down one path,
because the path is already there: an issue, a written brief, an agent that builds, a second that
reviews, a pull request. Then a one-line fix to a report costs an afternoon. The cure is a short written
list of what goes straight to the main branch, and one rule for getting back if it was wrong.

## Why it holds

- **Review is for risk, not for habit.** A review catches a wrong change before it reaches anyone. Where
  a wrong change is cheap to see and cheap to undo, the review costs more than the mistake.
- **`git revert` is the way back.** A direct commit that turns out wrong is undone by one new commit
  that reverses it. The history keeps both.
- **A list stops the argument.** Without one, each change is argued separately, and an agent will pick
  the heavier path every time, because nothing told it otherwise.

The size of it: without a list, a one-line correction to a report can take hours to pass through the
full path.

## You need

- A repository, and the minimum of git
  (Terminal and git for non-engineers (for members; not open yet)).
- A place for standing rules your assistant reads at the start of each session
  ([Instruction files are context, not enforcement](../../ai-fundamentals/how-assistants-work/instruction-files-are-context-not-enforcement.md)).

## Steps

1. **Write the two lists.** Adjust them to your project; the split below is where we started.

| Goes direct | Keeps a pull request and a review |
|---|---|
| Documents, notes, plans, handoffs | Code that is shipped to users |
| Your own working tools and scripts | Anything that guards: checks, tests that gate a merge, access rules, CI and deploy settings |
| A correction the owner asked for in words | Anything that touches money, sign-in, secrets or stored data |
| A small fix with no effect on behaviour (wording, a comment, a link) | A change you could not undo with one revert, such as a data migration |

2. **Mark direct commits in the subject.** Start the subject with a fixed word, for example
   `direct: fix the total in the weekly report`. You can then list them, count them and review them
   after the fact.
   *Check:* `git log --oneline --grep '^direct:'` lists them.

3. **Give the rule to your assistant.**
   > Say to your assistant: "Changes on the direct list go straight to the main branch with `direct:`
   > in the subject. Everything on the other list gets a branch, a pull request and a review. If a
   > change is on neither list, ask me."
   *Check:* asked where a given change would go, the assistant answers from the list.

4. **Decide where your own tooling goes.** Anything that guards a product keeps its pull request. The
   machinery of your own build loop may go direct only if each change is undone by one revert and its
   own tests pass before the commit, with a person reading it soon after it lands. The reason: the full
   path costs hours for a one-line fix to the loop, while a wrong change to it shows up in the next run.
   A change one revert cannot undo, or a tool with no tests, keeps the pull request.

5. **When unsure, use the pull request.** A change that starts as a document edit and grows into a
   script change has moved lists. Move it.

6. **Count the reverts.** Every few weeks, count the direct commits and how many were reverted. No
   reverts: the list may be too short. Several reverts of one kind: move that kind to the other list.
   *Check:* you have both numbers.

## What stays the same

- The main branch still runs its checks on every commit. Direct means no review beforehand; it does not
  mean unchecked.
- If the repository's settings refuse a push to the main branch, relaxing them is a decision about the
  whole repository. Many people keep product repositories locked and use the direct list only where
  documents and tools live.
- Nothing confidential belongs in a commit message, direct or not
  (Keep confidential data out of pull requests and issues (for members; not open yet)).

## You are done when

- The two lists are written where the assistant reads them.
- Direct commits can be listed by their subject.
- You have counted reverts at least once and changed the list, or decided not to.

## If it goes wrong

- **A direct commit broke something.** Revert it first, then decide which list that kind of change
  belongs on.
- **Everything drifts onto the direct list.** Re-read the right-hand column. Product code and the guards of
  a product do not move, however small the change looks.
- **The assistant still opens a pull request for a typing error.** The list is in a chat, not in the
  file it reads at the start of a session.

## Related

- Be interviewed before you build (for members; not open yet)
- Decision records that never rewrite history (for members; not open yet): record the list as a decision, so it is not argued again.
- [Change your site safely: preview, publish, roll back](../../web-building/your-first-website/change-your-site-safely.md)
- [GitHub in plain words](../../web-building/accounts-and-tools/github-in-plain-words.md)
