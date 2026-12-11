---
title: Tell your assistant what good looks like
summary: Set the design direction yourself before any code - audience, purpose, references, feel and constraints - then choose between plain mock-ups, write it down, and fix the usual faults of assistant-made sites in plain words.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
tags: [web-design, briefing, assistants]
---

# Tell your assistant what good looks like

An assistant left to itself builds an average site: centred, gradient-heavy, full of stock phrases.
The fix is to decide the direction yourself before any code is written, show it two or three plain
options, choose one, and have it written down. This takes about an hour and saves days of "make it
nicer".

## You need

- An assistant that can write and preview files. See [Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md).
- A rough idea of the content: what the site says and which pages it has. See [What a website is made of](../your-first-website/what-a-website-is-made-of.md).
- Three to five sites you like. See [Where to find design ideas](where-to-find-design-ideas.md).

## If you already have a picture of what you want

A screenshot, a photo of a sketch or a mock-up from a design tool is a strong start, and it replaces
steps 2 to 5 below. It still needs step 1, and three things a picture does not show.

1. Give the picture to your assistant. It must be an assistant that can look at images; ask it to
   describe what it sees before it builds, so you both know it read the picture correctly.
2. Say what the picture is: your own design, or another site you like. Your own design can be built
   as shown. Someone else's site is a reference: ask for the same structure and feel with your own
   words, images, colours and name, never a copy.
3. Say what the picture leaves out: how it should look on a phone (a screenshot shows one width),
   what each button and link does, and the real text and images, or that placeholders are fine for now.
   > Say to your assistant: "Build the home page to match this picture as closely as you can: the
   > layout, spacing, type and colours. Tell me what you could not make out and what you guessed.
   > Then show it at phone width, where I have no picture, and propose how it should stack."
4. Compare the built page with the picture side by side, and name the differences in design words
   ([Design words worth knowing](design-words-worth-knowing.md)). Expect two or three rounds.

Then go to step 7, so the result is written down.

## Steps

1. **Write down who the site is for and the one thing a visitor should do.** You do this; the assistant
   cannot. One sentence each.
   > Say to your assistant: "This site is for small restaurant owners in my city. The one thing a
   > visitor should do is book a fifteen-minute call."

   Check: if you cannot name one action, the site will not have a clear call to action. Decide first.

2. **Give three reference sites and what you like in each.** Use design words from
   [Design words worth knowing](design-words-worth-knowing.md).
   > Say to your assistant: "Site A: the whitespace and the single accent colour. Site B: the serif
   > headlines over plain text. Site C: the way each section has one heading, one line and one button.
   > Do not copy any of them."

3. **Name the feel in three adjectives.** "Calm, precise, warm." "Bold, playful, quick." Three words
   rule out most of the wrong answers.

4. **State the constraints.** The assistant follows limits far better than taste.
   > Say to your assistant: "One typeface, or two at most. A palette of a neutral, a dark text colour
   > and one accent. Generous whitespace. Left-aligned text. No gradients, no stock photos."

5. **Ask for two or three distinct directions as plain mock-ups before building.** The assistant makes
   them; you look.
   > Say to your assistant: "Before writing the site, make three static mock-ups of the home page in
   > clearly different directions, each a single HTML file I can open. Label each with its typeface,
   > palette and spacing. No other pages yet."

   Check: open each in your browser, on your computer and on your phone. If they look alike, ask again:
   "These are too similar. Make them differ in type, colour and layout."

6. **Pick one, and say what to change.** Mixing is fine if you say it precisely: "Direction 2, with the
   headline typeface of direction 1."

7. **Have the direction written down as a design file the assistant follows.** The assistant writes it;
   you read it. This is what keeps page five looking like page one. How to do it is on
   A design file your assistant follows (for members; not open yet).
   > Say to your assistant: "Write what we chose into DESIGN.md: the tokens, the components and the
   > do's and don'ts. Read it before every new screen."

8. **Only now, build the pages.** Ask for one page at a time, and look at each before the next. The
   steps from files to a live site are on
   [Build a site and put it live with your assistant](../your-first-website/build-and-deploy-a-site-with-your-assistant.md).

## Common faults, and the words that fix them

| What you see | What to say |
|---|---|
| Everything centred | "Left-align body text and headings. Centre only the hero, if anything." |
| Too many colours | "Use only the palette in DESIGN.md: one neutral, one text colour, one accent. Remove every other colour." |
| Gradients everywhere | "No gradients. Flat colour backgrounds only." |
| Uneven gaps between things | "Use only gaps from the spacing scale. Make the space between sections the same everywhere." |
| Generic stock phrasing ("Unlock your potential", "Seamless solutions") | "Rewrite every heading in plain words a customer would use. No marketing clichés. Here is how I would say it: …" |
| Cramped on a phone | "At phone width: one column, larger tap targets, at least 16 pixels of side margin, text no smaller than 16 pixels." |
| Every section looks the same | "Vary the layout: one section in two columns, one as cards, one as a single wide quote." |
| Emoji or icons on every line | "Remove decorative icons. Keep an icon only where it helps someone find something." |
| Many fonts or weights | "One typeface for text, one for headings, two weights each." |

Write the words yourself where it matters most: the headline, the call to action and the "about"
lines. An assistant's draft is a starting point; your voice is what makes the site yours.

## You are done when

- You can state the audience, the one action, the three adjectives and the constraints in a few lines.
- You chose one of several mock-ups, and the choice is written in DESIGN.md.
- The first built page matches the mock-up on a phone and a computer.

## If it goes wrong

- **The assistant ignores your constraints.** Point to the file: "Check this page against DESIGN.md and
  list every place it breaks a rule, then fix them."
- **You do not like any direction.** Go back to step 2 with different references; the problem is
  usually the input, not the assistant.
- **The site drifts after a few pages.** The design file is missing or not being read. Ask the assistant
  to read it at the start of every request, or to state the rules it is following before it edits.
- **You cannot say what is wrong.** Take a screenshot, paste it in, and say "something here feels off;
  name three things a designer would change and why." Then pick.

## Related

- [Design words worth knowing](design-words-worth-knowing.md)
- A design file your assistant follows (for members; not open yet)
- [Look at your site before anyone else does](../checking-in-the-browser/look-at-your-site-before-anyone-else-does.md)
- [Build a site and put it live with your assistant](../your-first-website/build-and-deploy-a-site-with-your-assistant.md)
- [Path: your first website](../../start/paths/your-first-website.md)
