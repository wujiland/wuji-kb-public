---
title: Which AI tool for which job
summary: A chooser between plain chat, a project, a scheduled or desktop agent, questions to your own knowledge base, a coding agent and a design surface, and the newcomer mistake it prevents.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://code.claude.com/docs/en/overview
tags: [assistants, getting-started, tool-choice]
---

# Which AI tool for which job

Most assistants now come in several forms: a plain chat, a chat with standing context (a project), an
agent that works through files on a schedule, a way to ask your own documents, a coding agent and a
design surface. Each knows different things and can do different things. Pick by the job: what the
tool must know, whether the work repeats, and whether it touches files, code or visuals.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## Why this matters

Using the wrong form is the commonest confusion for people new to AI tools. The classic case: a person
asks plain chat to explain their own refund procedure and gets a fluent, confident, generic answer. Plain
chat knows the world as it was when the model was trained. It knows nothing of your own procedures
unless you give them to it. The answer reads like knowledge and is a guess.

## You need

- An account with at least one assistant
  ([Choose an assistant that can build](../../web-building/accounts-and-tools/choose-an-assistant-that-can-build.md)).
- A real task in mind. The chooser works on tasks, not on curiosity.

## The six forms

| Form | Good for | Knows | Watch out for |
|---|---|---|---|
| **Plain chat** | A question, a draft, a brainstorm, a one-off analysis | The world, up to its training; what you paste | Every chat starts fresh; it knows nothing of you |
| **Project** (chat with standing context) | A recurring workstream: the same background every time | The files and instructions you attach to the project | Stale attachments are read as current |
| **Scheduled or desktop agent** | Recurring jobs, multi-step work over local files | The folders and tools you give it | Its output is a draft for review, not a record; a schedule that runs on your own computer runs only while that computer is on |
| **Questions to your own knowledge base** | "How do *we* do X?" | Your own pages, with citations | No citation usually means it fell back on general knowledge |
| **Coding agent** (for example Claude Code, which works in a terminal, an editor, a desktop app or the browser) | Code, tests, files in a folder, changes in git | The folder it runs in, its instruction files, its tools | It acts on your computer; read what it proposes before approving |
| **Design surface** | Visual first drafts: a page, a deck, a one-pager | The constraints you state | It gets you most of the way; finish elsewhere |

## Steps

1. **Say the job in one sentence.** "Draft a reply to this email" is a job. "Learn about AI" is not.
   You do this yourself. Check: the sentence names an output.
2. **Ask: does the answer depend on my own knowledge?** If yes, the tool must be able to read it: a
   project with the documents attached, or your own knowledge base
   ([Set up a personal knowledge base](../../personal-ai/personal-knowledge-base/set-up-a-personal-knowledge-base.md)).
   Plain chat is the wrong choice. Check: you can point at where that knowledge lives.
3. **Ask: will I do this again next week?** If yes, give it standing context (a project) or a schedule
   (a scheduled agent) so you stop re-explaining. Check: the instructions are written once, not retyped.
4. **Ask: does it touch files, code or a website?** If yes, use an agent that works in a folder, and
   brief it properly (The delegation brief (for members; not open yet)).
5. **Ask: is the output mainly visual?** Use a design surface for the first draft and state your
   colours, fonts and "never use" rules up front.
6. **Start the smallest form that fits.** You can always move up. Moving a habit down (from an agent
   with write access to a chat) is harder.

> Say to your assistant: "Here is my task: [one sentence]. Which of your modes or tools fits it best,
> and what do you need from me to do it well?"

## The first three things to try

1. Read this chooser once.
2. Ask your own knowledge base a real question plain chat could not answer, and open every citation.
3. Use plain chat on a real task from today, treating it as a capable colleague who has no memory of
   your context: give it the background it would need.

## You are done when

- For each of your recurring tasks you can name the form you use and why.
- You no longer ask plain chat questions only your own documents can answer.

## If it goes wrong

- **A confident answer about your own procedures, with no citation.** It came from general knowledge.
  Ask the tool that can read your pages, or attach the document.
- **The agent did more than you asked.** Its brief had no stop point. Add one.
- **The scheduled job did not run.** Check whether it runs on your own computer (which must then be on,
  with the program running) or on the vendor's servers.
- **The same background typed into every chat.** Move it into a project or an instruction file
  ([Instruction files are context, not enforcement](instruction-files-are-context-not-enforcement.md)).

## Related

- [Five habits for your first week with AI](five-habits-for-your-first-week-with-ai.md)
- [AI, LLM, model, tier: what the words mean and which to pick](ai-llm-model-and-tiers.md)
- [Skills, connectors, plugins, MCP: the vocabulary](skills-connectors-plugins-mcp.md)
- The delegation brief: hand over work with a stop point (for members; not open yet)
- [Ask your knowledge base, and keep the good answers](../../personal-ai/personal-knowledge-base/ask-your-knowledge-base-and-keep-the-answer.md)
