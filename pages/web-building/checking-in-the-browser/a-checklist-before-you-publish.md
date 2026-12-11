---
title: A checklist before you publish
summary: The checks to make before a site goes live and right after - content, links, phone and desktop, speed, accessibility, the things outside the page, privacy, and the live address on another device.
type: reference
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
sources:
  - https://pagespeed.web.dev/
tags: [testing, publishing, checklist, accessibility]
---

# A checklist before you publish

Go through these tables before a site, or a large change, goes live, and the last one right after. Your
assistant can do many of the checks and report back; the column "Who" says whether a check needs your
own eyes. Tick each line; a line you cannot tick is a fix, not a note.

Vendor facts on this page were checked against the vendors' own documents on 2026-12-04.

> Say to your assistant: "Go through the checklist on this page for my site. For each line, say pass,
> fail or 'needs me', with what you found. Fix the fails, then show me the list again."

## Content

| Check | Who |
|---|---|
| Every word read, aloud, on every page | You |
| No placeholder text left ("Lorem ipsum", "Your headline here", "TODO", sample names) | Assistant searches; you confirm |
| Names, dates and prices correct | You |
| Contact details correct: email, phone, address, and each one tried | You |
| The headline and the call to action say what you mean, in your words | You |

## Links

| Check | Who |
|---|---|
| Every link in the navigation, body and footer opens the right page | Assistant, then you on the main ones |
| Email links open a new message to the right address; phone links dial the right number | You, on a phone |
| Links to other sites open the right page and still exist | Assistant |
| No link points at the local preview (`localhost`) or a test address | Assistant |

## Phone and desktop

| Check | Who |
|---|---|
| Every page right at phone width (about 375 pixels) and computer width (about 1280 pixels) | Assistant with a browser tool, then you |
| Nothing runs off the side; no sideways scrolling on a phone | Both |
| Text readable without zooming; buttons large enough to tap | You, on a real phone |
| The menu opens and closes on a phone | You |
| The console shows no red errors on any page | Assistant |

How to look is on [Look at your site before anyone else does](look-at-your-site-before-anyone-else-does.md);
how the assistant can look is on [Let your assistant see the browser](let-your-assistant-see-the-browser.md).

## Speed

| Check | Who |
|---|---|
| Images sized to how large they show (no 4,000-pixel photo in a 400-pixel box) | Assistant |
| Images compressed, in a modern format where your site allows it | Assistant |
| No file larger than it needs to be: unused fonts, scripts and styles removed | Assistant |
| The page feels quick on a phone on mobile data, not only on home wifi | You |

For a second opinion, PageSpeed Insights ([pagespeed.web.dev](https://pagespeed.web.dev/))
takes a public address: paste it in and choose Analyze. Use it on the live or preview address.

## Accessibility

| Check | Who |
|---|---|
| Enough contrast between text and background, including grey text and text on buttons | Assistant measures |
| Alt text on every image that carries meaning; decorative images marked as such | Assistant |
| Headings in order: one main heading per page, then sub-headings, no levels skipped | Assistant |
| Every link, button and form field reachable with the Tab key, with a visible focus outline | You: put the mouse aside and try |
| Form fields have labels, not only grey hint text inside the box | Assistant |

## Outside the page

| Check | Who |
|---|---|
| Each page has its own title (the words in the browser tab) | Assistant |
| Each page has a meta description, the short summary search engines may show | Assistant |
| A favicon, the small icon in the tab | Assistant |
| A social preview image, shown when the link is shared in a chat | Assistant; you test by sending the link to yourself |
| A not-found page that helps a lost visitor back to the home page | Assistant; you visit a made-up address |

The words for these are on [Design words worth knowing](../design/design-words-worth-knowing.md).

## Privacy

| Check | Who |
|---|---|
| No personal data you did not mean to publish: home address, personal phone, other people's names or photos without their agreement | You |
| No secret in the repository: no password, token or key in any file, including old versions | Assistant searches; see [Keep passwords and tokens out of the chat](../accounts-and-tools/keep-secrets-out-of-the-chat.md) |
| Nothing in the published folder that was only meant for you (notes, drafts, exports) | Both |
| If the site collects anything (a form, visitor counts), you can say what and why | You |

## After publishing

| Check | Who |
|---|---|
| Open the live address on another device, on mobile data, not only your own computer | You |
| The address bar shows the padlock, and the address starts `https://` | You |
| Both forms of the address work, with and without `www`, if you use both | You |
| Send the link to yourself in a chat app and check the preview card | You |
| You know how to undo the release if something is wrong: see [Change your site safely: preview, publish, roll back](../your-first-website/change-your-site-safely.md) | You |

## Related

- [Look at your site before anyone else does](look-at-your-site-before-anyone-else-does.md)
- [Let your assistant see the browser](let-your-assistant-see-the-browser.md)
- [Change your site safely: preview, publish, roll back](../your-first-website/change-your-site-safely.md)
- [Domains and DNS in plain words](../domains-and-dns/domains-and-dns-in-plain-words.md)
- What to add after launch: forms, visitor counts, a login (for members; not open yet)
