---
title: Write the note when it happens, not at the close
summary: In a long session, a lesson promised "for the end" lives only in the assistant's working memory, and that memory is shortened as the session grows. Have the assistant put one or two lines in a file the moment something is learned, with the date and where the evidence is, and tidy at the close.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-08
tags: [long-sessions, notes, context, working-method, from-practice, listening-and-feedback]
---

# Write the note when it happens, not at the close

Something goes wrong in a long session with your assistant, you both see why, and the assistant says
"I will note that at the end". It means it. By the end, it no longer has it. The fix is a habit: the
note goes into a file at the moment the thing is seen, in one or two lines, and the end of the session
is for tidying notes that already exist.

## Why a promise for the end does not hold

An assistant can only hold so much of a conversation at once. When a session grows past that, the tool
shortens the older part into a summary so that work can go on. This is often called **compaction**
([What the model actually sees](../../ai-fundamentals/how-assistants-work/what-the-model-actually-sees.md)).
A summary keeps the outline: that a problem happened, and roughly what it was called. It drops what
makes a lesson usable: the date, the number, the file, the reason.

A to-do that exists only in the conversation is shortened along with everything else. Nothing was
written anywhere, so nothing is left to find.

One case of ours, to show the size of it: over a run of about 40 hours, an assistant said 19 times that
it would write up a lesson at the close, and wrote none. The session had been shortened at least twice,
and each time only a one-line name for each event survived. The detail was recovered afterwards only by
searching the saved transcript of the session, which took far longer than the notes would have.

## You need

- A session long enough to matter. A rule of thumb: anything you expect to last more than a few hours,
  or to be shortened even once.
- A file the assistant can write to: a notes file in the project folder, or a page in
  [your knowledge base](../personal-knowledge-base/add-something-to-your-knowledge-base.md).

## Steps

1. **Name the file at the start.** One file for the session's lessons, for example `notes/lessons.md`.
   Tell the assistant where it is before any work begins.

2. **Give the rule in one sentence.**
   > Say to your assistant: "When we learn something worth keeping, write it into `notes/lessons.md`
   > straight away: one or two lines, with today's date and where the evidence is. Never say you will
   > note it later."
   *Check:* the assistant repeats the rule back and names the file.

3. **Keep each note small.** Three things are enough:
   - what happened and what it taught, in a sentence or two;
   - the date, and the time if it matters (say which time zone);
   - where the evidence is: a file, a command and its output, a link.

   A note that takes a minute gets written. A note that needs an essay gets promised.

4. **Catch the promise when you hear it.** "I'll add that at the end" is the signal. Answer: "Write it
   now."
   *Check:* the file has a new line before the work goes on.

5. **Tidy at the close.** At the end, the assistant reads the file, merges repeats, moves each lasting
   lesson to where it belongs, and deletes what turned out not to matter. This is the only part that
   belongs at the end.
   *Check:* every line in the file has gone somewhere, or been deleted on purpose.

## What else this applies to

The same holds for anything you need at the end that exists only in the conversation: a list of things
to tell someone, numbers you measured along the way, decisions you made
(Decision records that never rewrite history (for members; not open yet)).
If it must survive the session, it goes into a file when it is said.

## You are done when

- The session has one notes file and the assistant knows where it is.
- Each lesson was written within minutes of being seen.
- At the close there was something to tidy.

## If it goes wrong

- **The notes file fills with trivia.** Keep the rule and raise the bar: "worth keeping" means you would
  act differently next time because of it.
- **The assistant still says "at the close".** The rule was said once, early, and has itself been
  shortened away. Put it in the instruction file the assistant reads at every start.
- **You found out too late.** Most tools keep a transcript of the session on your computer. The detail
  can be recovered from it by searching for the moments the assistant promised a note. Check the time
  zone of the transcript's timestamps before you quote a time.

## Related

- [Listening and feedback](../../ai-transformation/listening-and-feedback/index.md): the hub for every way use makes an AI system better.
- The delegation brief: hand over work with a stop point (for members; not open yet)
- Back up your AI set-up, and test the restore (for members; not open yet)
- [What the model actually sees](../../ai-fundamentals/how-assistants-work/what-the-model-actually-sees.md)
- [Add something to your knowledge base](../personal-knowledge-base/add-something-to-your-knowledge-base.md)
