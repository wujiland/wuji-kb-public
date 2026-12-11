---
title: "How a reply happens: the turn loop"
summary: "After reading its context, a model reasons, then either calls a tool and reads the real result, asks you a genuine question, or answers. Why this loop explains both its strengths and its false claims of success."
type: concept
level: 2
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
tags: [fundamentals, agents, tools]
---

# How a reply happens: the turn loop

Once the context is assembled, the model reasons about what to do next and takes one of three exits:
it calls a tool and reads the real result (and goes round again, often many times), it asks you a
genuine question and waits, or it decides it has enough and answers, sometimes after checking itself.
Risky actions pause for your approval. "Chat" and "coding agent" are the same loop with different
tools switched on.

## The loop, step by step

1. **Context is assembled** ([What the model actually sees](what-the-model-actually-sees.md)).
2. **The model reasons.** This includes deciding whether a skill or a tool applies.
3. **One of three exits:**
   - **(a) A tool is needed.** The model calls it, for example to read a file, search, run code or
     query a connected system. It reads the *real* result and goes back to step 2. This can happen many
     times inside one reply without you seeing each round.
   - **(b) It needs you.** A genuine judgement call ("which of these two accounts?") becomes a real
     question. The turn ends until you reply.
   - **(c) Nothing more is needed.** It may check its own work, then answers.
4. **Pauses before risk.** Actions that are risky or hard to undo, such as deleting, sending, buying
   or running a shell command, stop for your explicit approval where the product is set up that way.
5. **Sub-agents.** A large task can be handed to a helper agent that runs the same loop and returns
   one result, the way a tool call returns one result.

## One loop, many products

Neither "chat" nor "coding agent" is one fixed thing. Each is a **harness**: the program around the
model that decides which tools are on, when to ask permission and how to show you the work.

| Part of the loop | In a coding agent | In a chat app with tools on |
|---|---|---|
| The core loop | Always running | Runs whenever tools such as web search or code are on |
| Asking you | A structured question, often with options | The same |
| Checking its work | Often a dedicated step and checking skills | Checks written into tool instructions |
| Permission gates | Prompts before risky file or shell actions | Tiers: some actions blocked, some confirm-first, some free |
| Helper agents | Commonly available | Less common |

A chat with no tools switched on skips straight to the answer.

## What follows from the loop

- **Why it can claim success it did not have.** In exit (c) the model writes a summary of what
  happened. If an earlier tool result was an error it misread, the summary can still say "done". The
  remedy is to check the real artefact ([Five habits for your first week with AI](five-habits-for-your-first-week-with-ai.md)).
- **Why tools beat memory.** When the model reads a real result, it is grounded in it. When it answers
  from training, it is predicting. Ask for the source when it matters.
- **Why a good question is a good sign.** Exit (b) means it saw a real judgement call. Brief it so the
  questions come at the start, not halfway through
  ([Prompting current models](prompting-current-models.md)).
- **Why approval prompts matter.** The pause in step 4 is your control point. Read what it wants to do
  before approving, especially when it proposes something you did not ask for
  ([Prompt injection: the tells and what to do](../../personal-ai/staying-safe/prompt-injection-tells-and-responses.md)).

## If you build your own agent

The same primitives are what make an agent safe to use: the loop itself, a real way to ask a person,
and a pause before anything risky. An agent missing the second will guess; one missing the third will
act without you. More on this in
Build the loop, not the prompt (for members; not open yet).

## Related

- [What the model actually sees](what-the-model-actually-sees.md)
- [An agent is a model plus code](an-agent-is-a-model-plus-code.md)
- [Skills, connectors, plugins, MCP: the vocabulary](skills-connectors-plugins-mcp.md)
- Build the loop, not the prompt (for members; not open yet)
