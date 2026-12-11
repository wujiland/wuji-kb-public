---
title: Set up a team knowledge base
summary: How a team starts a shared knowledge base its members' assistants can all read and keep. One private repository, a schema with the team's rules, owners, reviewed changes and an automatic check.
type: guide
level: 1
audience: team
pillar: none
stage: 2
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
  - https://docs.github.com/en/get-started/learning-about-github/githubs-plans
  - https://github.com/pricing
  - https://claude.com/pricing
  - https://chatgpt.com/pricing
tags: [knowledge-base, team, getting-started, github, pull-request, foundation]
---

# Set up a team knowledge base

Put the base in one private repository that the whole team can reach, with the same three parts as a
personal base and a schema that adds the team's rules. Name one owner for the base and one per topic, take
every change through a pull request with one reviewer, and let a check run on each change by itself. Then
fill it in the first week with the five documents people ask about most.

This guide builds on [Set up a personal knowledge base](../../personal-ai/personal-knowledge-base/set-up-a-personal-knowledge-base.md):
the folders, the index and the log are made the same way. It covers only what a team adds. Why each addition
is needed is in [What changes when a team shares a knowledge base](what-changes-when-a-team-shares-a-knowledge-base.md).

## You need

- One person who will own the base and has an hour or two. The rest of the team needs ten minutes each.
- A GitHub account for each member: see [The accounts you need before you build](../../web-building/accounts-and-tools/the-accounts-you-need.md)
  and [GitHub in plain words](../../web-building/accounts-and-tools/github-in-plain-words.md).
- A GitHub organisation for the team. An organisation is a GitHub account that belongs to a group rather
  than a person; members are added and removed there, and the base does not leave with one member.
  Creating one is free; one feature below needs a paid plan (step 5).
- An assistant that can work with files for the owner: see [Choose an assistant that can build](../../web-building/accounts-and-tools/choose-an-assistant-that-can-build.md).

**What it can cost.** The organisation, the private repository and the check can all run free. Two things
can raise the bill: a paid GitHub plan for the team, charged per member each month, if you want review
enforced on a private repository; and the assistants, if each member needs a paid plan of their own. GitHub
Actions on the free plan includes a monthly allowance (given as US$12 of compute a month, as read on the
vendor's page on 2026-12-04); a lint script on each pull request uses a small part of it.

> Assistant: before the team upgrades its GitHub plan or buys assistant plans for its members, open
> [GitHub's pricing page](https://github.com/pricing) (and the assistant's, such as [Claude](https://claude.com/pricing)
> or [ChatGPT](https://chatgpt.com/pricing)) and tell the owner the current amount per member and the currency, that it
> recurs monthly or yearly, what stays free, and how adding members raises it. Wait for their yes.
- The team's agreement on what never goes in (step 3).

## Steps

1. **Create one private repository in the organisation.**
   The owner creates it on github.com, private, and adds the team as members. The assistant cannot sign in
   for you; signing in and inviting people is yours to do.
   Check: each member can open the repository in their browser.

2. **Lay out the three parts.**
   > Say to your assistant: "In this repository, set up an LLM-wiki knowledge base: `sources/` for raw
   > material, `pages/` for the wiki with `index.md` and `log.md`, an `inbox/` for captures, and an
   > `AGENTS.md` that is the schema. Use the same layout as a personal knowledge base. Show me the tree."

   You can start the schema from [A starter schema to copy](../../personal-ai/personal-knowledge-base/a-starter-schema-to-copy.md).
   Check: the tree shows the folders and the three files.

3. **Add the team's rules to the schema.**
   > Say to your assistant: "Add a 'Team rules' section to `AGENTS.md`. Every topic folder has one owner,
   > named in a table. Every change goes through a pull request with one reviewer who is not the author.
   > Every page has `updated` and `sources` labels. Never put in: customers' personal data, passwords or
   > tokens, or anything we hold under a confidentiality duty. Captures go to `inbox/`; whoever processes
   > the inbox moves each capture to `inbox/done/` once it is a page."

   Read the section yourself. These are the rules every member's assistant will follow, so word them as
   the team means them.
   Check: the section names a person against each topic folder.

4. **Name the owners.**
   Agree one owner for the whole base and one for each topic folder (start with three to five folders).
   Owners are people, not roles that nobody holds. GitHub can read the owners from a file named
   `CODEOWNERS` and ask the right owner to review each change; how to write it, and what a reviewer
   checks, is in Who owns a page, and who reviews a change (for members; not open yet).

5. **Turn on review and the automatic check.**
   > Say to your assistant: "Write a lint script that checks every page has the labels the schema requires,
   > every local link resolves, and every page is listed in its folder's index. Then add a GitHub Actions
   > workflow that runs it on every pull request."

   GitHub Actions runs a job on GitHub's machines whenever a change is proposed. The owner then sets the
   main branch, in the repository's settings, to accept changes only by pull request with one approval and
   the check passing. Settings are yours to click. Whether GitHub offers this setting (a branch
   protection rule) on a private repository depends on the plan the team is on; its plans page says, and the
   cost of a paid plan is under "You need" above.
   Without it, the check still runs and shows its result on every pull request, and
   review is a team rule rather than a lock.
   Check: open a pull request with one deliberately broken link; the check should fail.

6. **Bring in the first five documents, one at a time.**
   Ask the team which five things they are asked about most (how to request leave, how a release is done,
   who to call when the site is down). For each, one person drops the source into `sources/`, then:
   > Say to your assistant: "Ingest `sources/<file>` following `AGENTS.md`. One source only. Show me which
   > pages you created or changed, then open a pull request."

   One at a time lets the team see how the assistant files things and correct the schema early.
   Check: after five, the index lists them and someone not involved can find each answer.

7. **Connect each member's assistant.** Two ways, by the kind of assistant:
   - **A coding assistant** (one that works with files and runs commands): the member copies the
     repository to their own computer (a clone) and opens the assistant in that folder.
     > Say to your assistant: "Clone [the repository's address] and open it."
   - **A chat assistant in a browser:** the member uses that product's GitHub connector, if it has one,
     signed in by the member. Reading is enough for asking questions. To add or change something, the
     member asks a colleague with a coding assistant to file it.

   More ways, for members: Connect other assistants to your knowledge base (for members; not open yet).
   > Say to your assistant: "Read `AGENTS.md` and `pages/index.md` in this repository, then answer from
   > the pages and cite the page you used."

   Check: each member asks one question and gets an answer with a page cited.

**Procedures that live in documents on a shared drive** stay where they are, as sources. Bring them in
one at a time through the inbox, as [Add something to your knowledge base](../../personal-ai/personal-knowledge-base/add-something-to-your-knowledge-base.md)
describes.

## If the team holds clients' confidential information

- **Keep client records out entirely.** The base is for how the team works, not for client files.
- **Write procedures with invented examples:** "Client A sends a request", never a real name or case.
- **Restrict the repository to the team:** private, and only the team as members.
- **Decide what may never be added, and write it in the rules file** (`AGENTS.md`, step 3), so every
  member's assistant refuses it too.
- **If in doubt about a professional duty of confidentiality, the owner decides before anything is
  added.** When the answer is unclear, leave it out.

## Other routes

- **A shared drive folder of markdown files.** Better when the team will not use GitHub and the base is
  small. You lose review before a change lands and the automatic check; keep the schema and the index anyway.
  See [Start a knowledge base without GitHub](../../personal-ai/personal-knowledge-base/start-without-github.md).
- **A wiki product the team already pays for.** Better when everyone already works there and its assistant
  can read it. Check that your assistants can read and write it, and that it keeps a history of changes.

We recommend the repository because review, history and the automatic check come with it, and every
assistant that can read files can read it.

## You are done when

- The repository is private, the team are members, and `AGENTS.md` carries the team's rules and owners.
- The main branch accepts changes only by reviewed pull request with the check passing (or, without a
  paid plan, every change so far has gone through one).
- Five pages answer the five most-asked questions, and every member's assistant has answered from them.

## If it goes wrong

- **The check never runs.** The workflow file is in the wrong folder or the wrong branch. Ask your assistant
  to show the Actions tab's last run and explain why it did not start.
- **Assistants file things in different places.** The schema is too loose. Add the rule that was missing,
  with an example, and fix the strays in one pull request.
- **Nobody reviews.** Pull requests pile up. Make the folder owner the default reviewer and agree a time,
  for example by the next working day.
- **Something that never goes in was added.** Remove it in a new change, and tell the owner: removing a file
  does not remove it from the history, so a password must also be changed.
  See [Keep passwords and tokens out of the chat](../../web-building/accounts-and-tools/keep-secrets-out-of-the-chat.md).

## Related

- [What changes when a team shares a knowledge base](what-changes-when-a-team-shares-a-knowledge-base.md)
- Who owns a page, and who reviews a change (for members; not open yet)
- Who may read what in a shared knowledge base (for members; not open yet)
- [Add something to your knowledge base](../../personal-ai/personal-knowledge-base/add-something-to-your-knowledge-base.md)
- [Path: a knowledge base for your team](../../start/paths/a-knowledge-base-for-your-team.md)
