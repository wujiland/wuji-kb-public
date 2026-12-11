---
title: Set up a personal knowledge base
summary: Start a knowledge base of your own in an afternoon, with an AI assistant doing the typing. A private GitHub repository, a rules file, an index and a log, then your first source and your first question.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
  - https://docs.github.com/en/get-started/learning-about-github/githubs-plans
  - https://github.com/pricing
tags: [knowledge-base, getting-started, github, llm-wiki]
---

# Set up a personal knowledge base

You can have a working knowledge base of your own in an afternoon: a private place where what you read
and learn is written once, kept current by your AI assistant, and used by it to answer you. We recommend
a private GitHub repository holding plain markdown files in three folders, a rules file the assistant
follows, an index and a log. Your assistant does the typing; you sign in, decide and look.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## You need

- **An AI assistant that can work with files.** We recommend a coding assistant on your computer, such
  as Claude Code or Codex: it creates the files and saves them to GitHub for you. A chat assistant also
  works, but most chat connectors to GitHub can only read, so you will add each file on github.com by
  hand; if that sounds tiresome, [Start a knowledge base without GitHub](start-without-github.md) is the
  easier route. Not sure which you have:
  [Choose an assistant that can build](../../web-building/accounts-and-tools/choose-an-assistant-that-can-build.md).
  This is the one part that can cost money: a coding assistant may need a subscription, charged monthly
  or yearly, or be billed by use. That page says what stays free and tells your assistant to check the
  current price with you before you pay.
- **A GitHub account.** See [The accounts you need before you build](../../web-building/accounts-and-tools/the-accounts-you-need.md)
  and, if GitHub is new to you, [GitHub in plain words](../../web-building/accounts-and-tools/github-in-plain-words.md).
- **One real source to start with:** an article you liked, notes from something you are learning, a
  long answer from a chat you want to keep.

## Why a private GitHub repository

A repository is a folder that GitHub keeps for you, with a record of every change. We recommend it
because:

- **Every change has a history.** If the assistant gets something wrong, you can see what changed and
  undo it.
- **It is a free private backup.** GitHub's free plan includes unlimited private repositories, with a
  limited set of features that a personal base does not miss. Paid plans, charged monthly, are for teams
  ([GitHub pricing](https://github.com/pricing)).
- **Any assistant can read it,** today and later, because it is plain markdown: text files, nothing
  proprietary, readable by people and by every tool.
- **It moves with you.** The same base works on another computer, with another assistant.

Other routes work too: a plain folder on your computer or in a synced drive, a viewer such as Obsidian,
or a notes app. They are set out in [Start a knowledge base without GitHub](start-without-github.md).

## What you will build

    my-knowledge/
      AGENTS.md        the rules your assistant follows
      CLAUDE.md        one line pointing to AGENTS.md, for Claude Code
      sources/         raw material, kept exactly as captured
      inbox/           quick captures, waiting to be added
      pages/
        index.md       one line per page; read first
        log.md         a dated record of every change

The idea behind these parts is in [The LLM wiki pattern: a knowledge base your assistant keeps](../../knowledge-systems/llm-wiki/the-llm-wiki-pattern.md).

## Steps

1. **Create the private repository.** With a coding assistant:

   > Say to your assistant: Create a private GitHub repository called my-knowledge, and a folder for it
   > on this computer. If you need me to sign in to GitHub, tell me what to do and I will do it myself.

   With a chat assistant, create it yourself on github.com: make a new repository, name it
   `my-knowledge`, and choose **Private**.

   You do: sign in to GitHub yourself, in the browser, when asked. Never type a password or a token into
   the chat. Check: the repository appears on github.com, marked Private.

2. **Lay out the folders and files.**

   > Say to your assistant: In my-knowledge, create the folders sources, inbox, inbox/done and pages.
   > Put an empty file named .gitkeep in each folder that is still empty, so that GitHub keeps it.
   > Create pages/index.md with the heading "Index" and no pages yet, and pages/log.md with the heading
   > "Log". Then show me the folder tree.

   GitHub does not store an empty folder, which is why each empty one gets a placeholder file.
   Check: the tree matches "What you will build" above, apart from the two rules files.

3. **Add the rules file.** Open [A starter schema to copy into your knowledge base](a-starter-schema-to-copy.md),
   copy the file shown there, and paste it to your assistant.

   > Say to your assistant: Save the text I am pasting as AGENTS.md at the top of my-knowledge, exactly
   > as it is. Then create CLAUDE.md containing one line: Read AGENTS.md in this folder and follow it.

   Many assistants look for a file named `AGENTS.md`; Claude Code looks for `CLAUDE.md`, and the one-line
   file sends it to the same rules. Check: both files are there, and `AGENTS.md` has the full text.

4. **Save it to GitHub.**

   > Say to your assistant: Save everything to GitHub with the message "Start my knowledge base".

   Check: on github.com, the repository shows the folders and both rules files. A chat assistant that
   cannot write to GitHub gives you the text of each file instead; add them on github.com yourself.

5. **Add your first source.** Choose one real thing.

   > Say to your assistant: Read AGENTS.md. Then ingest this source: [paste the text, or give the link].
   > Tell me its main points first, and which pages you will write.

   You do: read the main points and say yes, or say what matters to you. Check: there are new pages in
   `pages/`, each listed in `pages/index.md`, the source is saved in `sources/`, and the log has an
   `ingest` entry at the bottom.

6. **Ask your first question.**

   > Say to your assistant: Using only my knowledge base, what does it say about [your subject]? Name the
   > pages you used.

   Check: the answer names your pages, and says so if something is not covered.

7. **Save again.** Ask the assistant to save the changes to GitHub, as in step 4.

## You are done when

- Your private repository holds the folders, the rules file, an index and a log.
- At least one source has become pages, listed in the index and recorded in the log.
- Your assistant has answered a question from those pages and named them.

From here, the habit is two guides: [Add something to your knowledge base](add-something-to-your-knowledge-base.md)
and [Ask your knowledge base, and keep the good answers](ask-your-knowledge-base-and-keep-the-answer.md).

## If it goes wrong

- **The assistant cannot create a GitHub repository.** Create it yourself on github.com (step 1, chat
  route), then ask the assistant to copy it to your computer, or to work in it through its connector.
- **The assistant asks for your password or a token.** Do not give it in the chat. Sign in through the
  browser or the prompt your own computer shows. See
  [Keep passwords and tokens out of the chat](../../web-building/accounts-and-tools/keep-secrets-out-of-the-chat.md).
- **The pages ignore the rules.** Ask the assistant to read `AGENTS.md` again, then redo the step. Start
  every new session with "Read AGENTS.md".
- **The repository says Public.** Make it private before adding anything personal; ask your assistant
  to show you where, and make the change yourself on github.com.

## Related

- [A starter schema to copy into your knowledge base](a-starter-schema-to-copy.md)
- [Add something to your knowledge base](add-something-to-your-knowledge-base.md)
- [Start a knowledge base without GitHub](start-without-github.md)
- [The LLM wiki pattern: a knowledge base your assistant keeps](../../knowledge-systems/llm-wiki/the-llm-wiki-pattern.md)
- [Path: your first knowledge base](../../start/paths/your-first-knowledge-base.md)
- [Set up a team knowledge base](../../knowledge-systems/team-knowledge-base/set-up-a-team-knowledge-base.md)
