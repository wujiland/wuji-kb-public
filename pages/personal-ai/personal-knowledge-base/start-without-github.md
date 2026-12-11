---
title: Start a knowledge base without GitHub
summary: A knowledge base can live in a plain folder on your computer or in a synced drive, viewed in Obsidian or a notes app that keeps markdown files. Same rules, same jobs; what changes is backup and the history of changes.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
tags: [knowledge-base, getting-started, obsidian, local-folder]
---

# Start a knowledge base without GitHub

You do not need GitHub to have a knowledge base. A plain folder of markdown files on your computer, or
in a drive that syncs to the cloud, works with the same rules file, the same folders and the same three
jobs. What you give up is GitHub's record of every change and its private backup; a synced drive gives
back the backup, and the folder can become a GitHub repository later without changing anything inside it.

## You need

- **An AI assistant that can work with files in a folder on your computer,** such as a coding assistant.
  See [Choose an assistant that can build](../../web-building/accounts-and-tools/choose-an-assistant-that-can-build.md).
  A chat assistant that cannot open your files can still be used; see "A chat assistant only" below.
- **A place for the folder:** your own computer, or a folder that a drive service syncs.
- **One real source to start with.**

## Choose where it lives

| Where | Good for | Watch out for |
|---|---|---|
| A plain folder on your computer | The simplest start; nothing to sign up for | No backup unless you make one; no record of changes |
| A folder in a synced drive | A backup and access from your other devices | The assistant must work on the computer where the folder is synced; avoid editing the same page on two devices at once |
| The same folder, opened in Obsidian | Reading and browsing your pages comfortably, with a map of how pages link | Obsidian is a viewer and editor over the folder; the files stay plain markdown |
| A notes app | Only if it keeps your notes as markdown files in a folder you can see | If it keeps them inside the app, your assistant cannot read them directly |

A plain folder costs nothing. A synced drive, a viewer or a notes app may be free up to a limit (storage, devices, or
syncing) and charge monthly or yearly beyond it; prices were not checked for this base. Before you pay for one, have
your assistant open that service's own pricing page with you and tell you the amount, whether it recurs and what stays
free. The assistant itself can also cost money: see
[Choose an assistant that can build](../../web-building/accounts-and-tools/choose-an-assistant-that-can-build.md).

Karpathy's note on the LLM wiki uses Obsidian as the place to read the wiki while the assistant writes
it, and mentions the Obsidian Web Clipper, which turns a web article into a markdown file, as a quick way
to capture sources. Its graph view shows which pages are hubs and which are linked
to nothing. If a viewer offers its own style of link, keep to ordinary markdown links, such as
`[Title](other-page.md)`, so that any other tool or assistant can still follow them.

## Steps

1. **Make the folder.** Choose the place from the table above.

   > Say to your assistant: Create a folder called my-knowledge in [the place], with the folders
   > sources, inbox, inbox/done and pages. Create pages/index.md with the heading "Index" and
   > pages/log.md with the heading "Log". Show me the folder tree.

   Check: you can see the folders in your file browser.

2. **Add the rules file.** Copy the file from
   [A starter schema to copy into your knowledge base](a-starter-schema-to-copy.md) and paste it to your
   assistant.

   > Say to your assistant: Save the text I am pasting as AGENTS.md at the top of my-knowledge, exactly as
   > it is. Then create CLAUDE.md containing one line: Read AGENTS.md in this folder and follow it.

   The rules file's last section, about saving to GitHub, does nothing in a plain folder; leave it for
   later.

3. **Add your first source and ask your first question.** Follow
   [Add something to your knowledge base](add-something-to-your-knowledge-base.md) and
   [Ask your knowledge base, and keep the good answers](ask-your-knowledge-base-and-keep-the-answer.md).
   They work the same here.

4. **Arrange a backup** if the folder is only on your computer: a synced drive, or a regular copy to
   another disk. You do this yourself.

## A chat assistant only

If your assistant cannot open files on your computer, you can still keep a base by hand. Keep the folder
yourself. At the start of a conversation, give the assistant `AGENTS.md` and `pages/index.md`, then the
pages it asks for. Ask it to return each new or changed page in full, and save them into the folder
yourself. It is slower, and it is a reason to move to an assistant that works with files when you can.

## Moving to GitHub later

The folder is already in the right shape. When you want history and a private backup, ask an assistant
that can work with files to turn the folder into a private GitHub repository and save everything to it,
with an empty `.gitkeep` file in any folder that is still empty (GitHub does not keep empty folders).
Nothing else inside changes. The reasons and the steps are in
[Set up a personal knowledge base](set-up-a-personal-knowledge-base.md).

## You are done when

- Your folder has the rules file, the three folders, an index and a log.
- One source has become pages, listed in the index and recorded in the log.
- You know where the backup is, or that you have chosen not to have one yet.

## If it goes wrong

- **Duplicate files appear with "conflict" in the name.** The same page was changed on two devices
  before they synced. Ask the assistant to compare the two and keep one.
- **The assistant cannot see the folder.** It must run on the computer where the folder is. Give it the
  folder's full location.
- **Links do not work in your viewer.** Check that they are ordinary markdown links to the file name.

## Related

- [Set up a personal knowledge base](set-up-a-personal-knowledge-base.md)
- [A starter schema to copy into your knowledge base](a-starter-schema-to-copy.md)
- [Add something to your knowledge base](add-something-to-your-knowledge-base.md)
- [The LLM wiki pattern: a knowledge base your assistant keeps](../../knowledge-systems/llm-wiki/the-llm-wiki-pattern.md)
- [GitHub in plain words](../../web-building/accounts-and-tools/github-in-plain-words.md)
