---
title: Instruction files are context, not enforcement
summary: An instruction file such as CLAUDE.md or AGENTS.md is a standing brief the assistant reads, not a rule it must obey. What belongs in one, how short to keep it, and what to use for rules that must hold every time.
type: concept
level: 2
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://code.claude.com/docs/en/memory
  - https://agents.md/
tags: [fundamentals, instruction-files, guardrails]
---

# Instruction files are context, not enforcement

An **instruction file** is a short standing brief the assistant reads at the start of every session:
what the project is, how you work, what it cannot guess. Two common names: Claude Code reads
`CLAUDE.md`, and `AGENTS.md` is an open format that many coding agents read (Claude Code can read it
too). It is context: the model reads it and usually follows it, but on any given turn it can miss a
rule. Anything that must happen every time needs a mechanism that does not depend on the model
remembering: a permission setting, a hook (a small script the tool runs automatically before or after
an action), or a check that fails. Claude Code's own documents say the same: its instruction files are
context, not enforced configuration.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

## What it solves

- You stop re-explaining the same background in every session.
- The assistant follows *your* way of working instead of its generic defaults.
- Decisions that should outlive a chat have a home.

## What goes in

The highest-value content is local knowledge the model cannot guess:

- what this project is and who it is for, in two lines;
- conventions that differ from the usual (naming, folders, language, spelling);
- the traps: "the build passes even when X is broken, so check Y";
- what the assistant may do without asking and what it must ask about first;
- pointers to longer documents, not copies of them.

What stays out: tutorials the model does not need, long histories, anything secret, and **executable
commands**. An agent reading a command in its instructions may run it. Describe what should be
done; do not paste the command line.

## Keep it short

A focused page beats a long one. Long instruction files are read with less care, and the rule that
matters gets lost among the ones that do not. Claude Code's documents, for example, suggest keeping
each `CLAUDE.md` under 200 lines. A size budget can itself be a control: an automatic check that fails
when the files grow past the limit you set.

## One file, not two

Different tools look for different file names. Keep one real file and have the other point to it, so
the two can never drift apart. In Claude Code, for example, a `CLAUDE.md` holding the line `@AGENTS.md`
pulls in the shared file. Files can also be layered: a personal file that applies to all your projects,
a project file at the root, and narrower files in sub-folders. With `AGENTS.md`, the file nearest to
the work wins.

## When a rule must always hold

| Need | Instruction file | Stronger mechanism |
|---|---|---|
| "Prefer short sentences" | Yes | Not needed |
| "Never read files in the secrets folder" | Not enough | A permission deny rule the assistant cannot override |
| "Always show me the link after opening a pull request" | Decays in long sessions | A hook that checks and nudges |
| "Never push straight to the main branch" | Not enough | Branch protection (a repository setting that refuses such pushes) |
| "Pages must have a title" | Not enough | A lint check (an automatic style check) that fails |

A useful test: if breaking the rule once would cost you real harm, it does not belong only in prose.
Writing "you MUST" in capitals does not change this.

## Keep it alive

- When a review finds a recurring mistake, add one line where the next session will read it.
- After an incident, put the lesson where the next project sees it automatically, not in a note
  nobody reopens.
- Remove lines that no longer apply. A stale rule is read as current.

## Related

- [What the model actually sees](what-the-model-actually-sees.md)
- [A personal guardrail file](../../personal-ai/staying-safe/a-personal-guardrail-file.md)
- [Prompting current models: say what done looks like](prompting-current-models.md)
- [A starter schema to copy into your knowledge base](../../personal-ai/personal-knowledge-base/a-starter-schema-to-copy.md)
