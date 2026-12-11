---
title: An agent is a model plus code
summary: A model handles language and judgement; code handles numbers and anything with one right answer. How to tell which did the work, why "the model said so" is never a source, and when a repeated calculation should become a real job.
type: concept
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
tags: [fundamentals, agents, determinism]
---

# An agent is a model plus code

An **agent** is a language model plus code it can write and run. The model understands what you want
and judges the results; the code does anything that must be exact: arithmetic, totals, filtering,
transforming data. So for any figure you rely on, ask how it was computed. The honest answer names a
script or a tool, never "the model worked it out".

## Why the model is not a calculator

A language model predicts text. Ask it to add up a long column and it may give you a number that looks
right and is not. Ask the same question twice and you may get two answers. That is fine for a draft
paragraph and wrong for a balance, a count or a date calculation.

## How an agent does exact work

1. You state the intent: "total the invoices from March by supplier".
2. The model writes a small program for that.
3. The program runs and reads the real data.
4. The model reads the program's output and presents it to you.

The model translates intent into code; the code computes; the model explains. Many assistants let you
expand the working view to see the code and the tool calls. Look, the first few times.

## The practical rule

| Kind of work | Who should do it | What you check |
|---|---|---|
| Prose, drafting, explaining, judging, summarising | The model | Facts and citations |
| Numbers, sums, counts, filters, dates, anything with one right answer | Code the agent writes and runs, or a system that computes | The code and its inputs |

If a result matters, ask: "How did you compute this? Show me the code and what it read." If the answer
involves no code and no tool call, treat the number as a guess.

## Lineage: the script is the source

**Lineage** means being able to say where a number came from. "The model said so" is never lineage.
"The agent wrote this script, here it is, and here is the file it read" is. When you review a result,
review the code path, not the chat transcript.

For anything you will rely on later:

- Keep the script and a note of its inputs beside the result.
- Prefer reading the data from its source each time over pasting numbers into the chat.

## When a repeated calculation should become a real job

An agent run fresh each time writes fresh code each time. That is fine once. For a report you produce
every month, it means a slightly different program every month, never tested. When a calculation
repeats:

1. Save the script that worked.
2. Add a check with a known answer (a small test).
3. Run it on a schedule or with one command, the same way every time.
4. Let the model write the commentary around the numbers, not the numbers.

The same holds for dashboards: the code runs and draws; the model does not.

## Where this goes next

The same split, model for intent and code for anything trust-critical, is the core of building
reliable agents: when the model drifts on something that must be right, take it out of that step and
let code do it. See Build the loop, not the prompt (for members; not open yet).

## Related

- [AI, LLM, model, tier: what the words mean and which to pick](ai-llm-model-and-tiers.md)
- [How a reply happens: the turn loop](how-a-reply-happens.md)
- [Five habits for your first week with AI](five-habits-for-your-first-week-with-ai.md)
- Build the loop, not the prompt (for members; not open yet)
