---
title: "Prompting current models: say what done looks like"
summary: Current models read literally and work best with the whole task up front. Define done before you write, front-load the context, allow uncertainty, check the real result, and fix repeated failure with a capability, not sterner words.
type: guide
level: 2
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
tags: [prompting, assistants]
---

# Prompting current models: say what done looks like

Current models are most accurate when the first message holds the whole task: the goal, the
background, the constraints and a checkable description of "done". They read literally: they do not
quietly widen an instruction or infer a request you did not make, so vague prompts that worked on
older models now underperform. When a model keeps failing, the cure is a missing tool, piece of data
or check, not louder wording.

## You need

- An assistant and a real task ([Which AI tool for which job](which-ai-tool-for-which-job.md)).
- Ten minutes to think before typing. That is the whole trick.

## Steps

1. **Write "done" first.** Before the prompt, write the criteria you will check the result against.
   Concrete and checkable: "a table of each account with its balance, sorted by value, no placeholder
   rows", not "sort out the accounts". Check: someone else could tell from your criteria whether the
   result passes.
2. **Front-load everything.** Put the goal, the audience, the background, the sources, the constraints
   and the "done" criteria in message one. Drip-feeding context across turns costs more and usually
   ends worse. Check: you did not need to add "oh, and…" afterwards.
3. **Say exactly what you mean.** If you want it to apply a rule to every file, say every file. If you
   want suggestions as well as the fix, ask for them. It will not infer what you left out.
4. **Give permission to be unsure.** Add "If you are unsure, say so. Do not guess." This removes the
   pressure to fill a gap with something plausible.
5. **Ask for questions first on anything non-trivial.** "Before you start, ask me anything you need."
   Questions at the start are cheap; at the end they cost a redo.
6. **Check the real result.** Open the file, the page, the sent message. A summary is a claim
   ([Five habits for your first week with AI](five-habits-for-your-first-week-with-ai.md)).
7. **When it fails twice, add a capability.** "Try harder" and "you MUST" do not close a gap. Ask:
   what is it missing? A tool to read the real data, the document it should follow, a check that tells
   it when it is wrong, or a stronger model ([AI, LLM, model, tier](ai-llm-model-and-tiers.md)).
8. **Save what you retype.** A prompt you have written twice becomes a skill or a template
   ([Skills, connectors, plugins, MCP](skills-connectors-plugins-mcp.md)).

## A first-message template

```
Goal: <one sentence: what I want and why>
Audience: <who will read or use the result>
Background: <what you need to know that you cannot guess>
Sources: <the files, pages or data to use; nothing else>
Constraints: <what must not change; tone; length; what you may not do without asking>
Done when:
- <checkable criterion>
- <checkable criterion>
If you are unsure about anything, say so instead of guessing. Ask me your questions before you start.
```

## Wide jobs: many helpers, one checked answer

Some jobs are wide rather than deep: check 300 files for one pattern, read forty sources. Some
assistants can split such a job among many helper agents at once. It suits work made of independent,
checkable pieces, and it can cost far more than a normal session. If you use it, give each run:

- **a scope:** start with one folder, read-only;
- **a quality gate:** a separate reviewer checks each finding (the maker is never the checker);
- **a named deliverable:** the one file or table you get back;
- **a cost ceiling:** cheap models for scanning, the strong model only for the final synthesis.

For a large change such as a migration, run three separate jobs: plan, then implement (on a branch,
with tests as the gate), then verify. One giant plan-and-edit run is how big mistakes happen quietly.

## You are done when

- Your first messages carry a "done when" list.
- You fix repeated failures by adding a tool, data or a check, and you can say which.

## If it goes wrong

- **The reply is dense and full of terms you do not know.** Say "wait, back up". A good assistant
  should go back to where the confusion started, define its terms and re-explain in plain words. You
  can make this standing behaviour with a line in your instruction file
  ([Instruction files are context, not enforcement](instruction-files-are-context-not-enforcement.md)).
- **It did something you did not ask for.** Your brief had no limits. Add constraints and a stop point
  (The delegation brief (for members; not open yet)).

## Related

- [Five habits for your first week with AI](five-habits-for-your-first-week-with-ai.md)
- [What the model actually sees](what-the-model-actually-sees.md)
- The delegation brief: hand over work with a stop point (for members; not open yet)
- [Tell your assistant what good looks like](../../web-building/design/tell-your-assistant-what-good-looks-like.md)
