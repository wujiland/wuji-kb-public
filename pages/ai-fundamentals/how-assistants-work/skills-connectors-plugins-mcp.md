---
title: "Skills, connectors, plugins, MCP: the vocabulary"
summary: "What a skill, a connector, a plugin and an MCP server each are, when a skill is worth building and when it is not, and why a connector signed in as you reaches exactly what you can reach."
type: reference
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-09
sources:
  - https://agentskills.io/specification.md
  - https://code.claude.com/docs/en/skills
  - https://modelcontextprotocol.io/docs/getting-started/intro
tags: [fundamentals, vocabulary, skills, mcp]
---

# Skills, connectors, plugins, MCP: the vocabulary

A **skill** is packaged know-how the assistant loads when a task calls for it. A **connector** is
access to one outside system. A **plugin** is a boxed set of skills, tools and connectors installed
together. **MCP** (Model Context Protocol) is the open standard that lets an assistant use another
system's tools. Each changes what the assistant knows or can do, so each deserves the same care as
your own access.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## The four terms

| Term | What it is | Plain comparison | You use it when |
|---|---|---|---|
| **Skill** | A folder of instructions, examples and small scripts, loaded only when the task matches | A colleague's checklist for one kind of job | You keep typing the same instructions |
| **Connector** | A ready-made, signed-in door into one system (calendar, documents, chat) | A key to one room | The assistant needs to read or act in that system |
| **Plugin** | A bundle of skills, tools and connectors, installed once, with a version | A toolkit in one box | A whole workflow should arrive ready |
| **MCP server** | A program that exposes a system as tools any compatible assistant can call | A socket standard: any plug that fits works | You connect a system that has one, or build one |

## Skills

- **More than a saved prompt.** Under the open Agent Skills format, a skill is a folder with a
  `SKILL.md` file (a name, a description, then instructions) and optional scripts, references and
  templates. Only the name and description are loaded at the start; the full body is read when a task
  calls for it. That keeps everyday context small.
- **Its value is the gotchas,** your local rules and "never do X here" notes. The model already knows
  how to write and how to code; a skill that teaches basics adds noise.
- **Invoked by name** (in Claude Code, by typing `/name`), or picked up by the assistant from the
  task. Write the description as "Use when …", because models reach for skills cautiously.
- **Manual-only skills** (in Claude Code, the setting `disable-model-invocation: true`) cannot be
  triggered by the assistant on its own. That is a feature for
  anything that sends, posts or spends.
- **When a skill's output disappoints, improve the skill, not the output.** Fixing the one result helps
  once; fixing the skill helps every time.

**Build one when:** you wrote the same instructions twice; there is a specific failure you can test
for; or the work has traps the model falls into without local knowledge.

**Do not build one when:** the real problem is a vague prompt; the assistant only needs access (give
it a connector or tool instead); it would be a dump of documentation (cutting a generated skill down
to its hand-written gotchas usually makes it more accurate, not less); you
cannot tell whether it helps; or a hard check would do the job better than prose.

## Connectors and plugins

- A connector does what its sign-in allows, no more. It saves copying and pasting, and it lets the
  assistant take real actions.
- Treat every reachable system as your own access. Do not route secrets or restricted data through it.
  Early on, check actions in the real system, not in the assistant's summary.
- **Plugins run with your privileges.** Install only from sources whose contents you can read. Adding a
  new source is a security decision, not a convenience.

## MCP

- An MCP server exposes a system (a database, an API, files) as tools, each with a description of
  when to use it. "The assistant can now reach X" usually means an MCP server for X was connected.
- **Identity:** for a server on the web, the first use often opens a browser sign-in so the server acts
  as *you*. Every call
  then runs with exactly your access, which is why an assistant reaching a system is as safe as you
  reaching it. Scheduled jobs and bots have no person to sign in, so they use separate machine
  identities with narrow permissions.
- **One sign-in for many servers:** you or your organisation can put your servers behind one sign-in (a
  portal) from the second server on, so a person connects and signs in once instead of once per server.
- **Under the hood it is an ordinary program interface.** Ordinary code can call it without a model. Its answers
  are shaped for a model (wordy, self-describing), so for high-volume links between two programs a
  purpose-built API is usually better.

## Related

- [Which AI tool for which job](which-ai-tool-for-which-job.md)
- [Instruction files are context, not enforcement](instruction-files-are-context-not-enforcement.md)
- Connect other assistants to your knowledge base (for members; not open yet)
- [Connecting systems](../../connecting-systems/index.md): connecting an assistant to live systems safely
- [Prompt injection: the tells and what to do](../../personal-ai/staying-safe/prompt-injection-tells-and-responses.md)
