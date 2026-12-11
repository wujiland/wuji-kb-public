---
title: Components and design skills to start from
summary: Ready-made component libraries and design skills an assistant can use, what each is said to offer, when they help and when plain HTML and CSS is enough. A dated list, not a rule.
type: reference
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://www.threads.com/@creativetimofficial/post/Df0W_zDiASF
  - https://www.threads.com/@0mar_samad/post/Dfzo6E_EYGL
  - https://www.threads.com/@terrancehahaha/post/DgSa2VYo7HL
tags: [web-design, components, skills]
---

# Components and design skills to start from

Two kinds of thing can give an assistant a better starting point than a blank page. A **component
library** is a collection of ready-made, coded parts (buttons, cards, menus, animated backgrounds) the
assistant copies into your site. A **design skill** is a set of written instructions an assistant loads
to do one design job better, such as choosing a layout or critiquing a page. Neither decides what your
site should feel like; that stays your job.

This is a dated list of what was being recommended on 2026-12-04, taken from public posts on Threads
(the sources below). It is not an endorsement and not a rule. Projects change, move and close; check
each one, and its licence, before you use it.

## When a component library helps, and when it is overkill

| Your site | What we recommend | Why |
|---|---|---|
| A few pages: a portfolio, a small business, an event | Plain HTML and CSS, written by your assistant | Fewer files, nothing to install, nothing to update. A library adds a build step and a framework you then have to keep. |
| An app with many screens, forms and states | A component library | The same button, field and menu on fifty screens is exactly what a library is for; it keeps them consistent. |
| A landing page that should feel lively | A single animated component, copied in, not a whole library | One striking element is enough; a page full of motion tires visitors. |

Most libraries below are built for React (a common way of writing web apps in JavaScript) and Tailwind
(a way of styling with short class names). If your assistant built your site as plain HTML and CSS,
ask it whether a component can be used without them before you choose one.

## Component libraries

| Library | What the post that recommends it says |
|---|---|
| [21st.dev](https://21st.dev) | Copy-and-paste React and Tailwind components, which you can also hand to your assistant. |
| [reactbits.dev](https://reactbits.dev) | 216 animated React components and backgrounds. |
| [magicui.design](https://magicui.design) | Over 150 open-source animated components for landing pages. |
| [uiverse.io](https://uiverse.io) | Described as the largest community library of open-source interface elements. |

## Design skills and tools

| Name | What the post that recommends it says | Where |
|---|---|---|
| Hallmark | Layouts and visual direction | [github.com/Nutlope/hallmark](https://github.com/Nutlope/hallmark) |
| Anatomy | Interactive explainers drawn in SVG and WebGL (ways of drawing graphics in a browser) | [github.com/wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) |
| React Bits | Ready-made components; the same name as reactbits.dev above | [github.com/DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) |
| Animate | Purposeful motion in an interface | [github.com/emilkowalski/skills](https://github.com/emilkowalski/skills/tree/main/skills/animate) |
| Impeccable | Critique and polish | [github.com/pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| uiux-pro-max-skill | Named in one post as a well-known design skill; no address given | — |

How to install a skill depends on your assistant; ask it, and read what a skill does before you add it.
A skill is instructions your assistant will follow, so add only ones from sources you trust.

> Say to your assistant: "Read the README of this design skill and tell me in five lines what it does,
> what it needs installed, and whether it fits a plain HTML site. Do not install anything yet."

## The caution we agree with

One of the posts makes the point plainly: design skills, even well-known ones, only polish small
details of an interface. They do not supply the direction. Who the site is for, the one thing a visitor
should do, the feel and the constraints are decisions you make first, as set out in
[Tell your assistant what good looks like](tell-your-assistant-what-good-looks-like.md). A skill or a
library then helps carry those decisions out neatly.

The other trap is mixing sources. Three components from three libraries, each with its own corners,
shadows and motion, look like three sites. Pick one library, or none, and hold every component to the
same design file (for members; not open yet).

## Related

- [Where to find design ideas](where-to-find-design-ideas.md)
- A design file your assistant follows (for members; not open yet)
- [Choose how to build your site: a site builder, or files your assistant writes](../your-first-website/choose-how-to-build-your-site.md)
- [Choose an assistant that can build](../accounts-and-tools/choose-an-assistant-that-can-build.md)
