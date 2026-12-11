---
title: Look at your site before anyone else does
summary: Check your own site in the browser before visitors do - the local and live previews, the browser's developer tools in plain words, a real phone, reading every word and clicking every link - and how to report what is wrong.
type: guide
level: 1
audience: personal
pillar: none
sector: any
exposure: public
updated: 2026-12-04
tags: [testing, browser, developer-tools]
---

# Look at your site before anyone else does

Your assistant can write a page that is correct in code and still wrong on screen: a button off the
edge of a phone, a picture missing, a typo in the headline. You find these by looking: in a preview
on your computer, with the browser's built-in tools set to phone size, on a real phone, and by reading
and clicking everything. It takes ten minutes per page and is the cheapest check there is.

## You need

- A site your assistant has built, with a way to preview it. See [Build a site and put it live with your assistant](../your-first-website/build-and-deploy-a-site-with-your-assistant.md).
- A desktop browser: Chrome, Edge, Firefox or Safari.
- Your own phone.

## Steps

1. **Open the local preview.** A local preview is your site running on your own computer, at an address
   such as `http://localhost:8787`, seen by nobody else. Your assistant starts it and gives you the
   address; you open it in your browser.
   > Say to your assistant: "Start the local preview and give me the address to open."

   Check: the page loads and looks like the latest change you asked for.

2. **Open the live preview, if your host gives one.** Many hosts publish each change at a separate
   preview address before it goes to your real one. How this works for your site is on
   [Change your site safely: preview, publish, roll back](../your-first-website/change-your-site-safely.md).
   Check the preview, not only your computer: it is what visitors will get.

3. **Open the browser's developer tools.** Every desktop browser has a built-in panel for looking under
   the page. Right-click anywhere on the page and choose **Inspect**. (In Safari, first turn on the
   developer features in Safari's settings, under Advanced.) A panel opens beside or below the page. You
   need only three parts of it.

4. **See the page as a phone, with the device toolbar.** In Chrome and Edge, click the small icon of a
   phone and tablet at the top left of the panel; in Firefox, the responsive design mode icon. The page
   shrinks to a phone's width, and you can choose a device or drag the width.
   Check: at about 375 pixels wide (a common phone width), nothing runs off the right edge, the text is
   readable without zooming, and buttons are large enough to tap.

5. **Look at the console for red errors.** Click the **Console** tab. Red lines are errors: something
   on the page failed. You do not need to understand them; copy them to your assistant.
   Check: reload the page with the console open. No red lines is the goal.

6. **Glance at the network tab, only to notice a missing file.** Click **Network** and reload. Each row
   is a file the page asked for. A row in red, or with the status 404 (not found), is a picture, font or
   style the page could not find.

7. **Look on a real phone.** The device toolbar is a good guess, not a phone. Open the live preview or
   the live address on your own phone. Tap through every page. Turn the phone sideways once.

8. **Read every word aloud.** Reading aloud catches typos, repeated words and stiff phrasing that the
   eye skips. Check names, prices, dates, the email address and the phone number twice.

9. **Click every link and button.** Every link in the navigation, the body and the footer. Every
   button. Every email and phone link should open the right app with the right address.

## What to tell your assistant when something is wrong

Say what you see, where it is, on what screen size, and paste a screenshot. An assistant fixes a fault it
can locate far faster than one it has to guess.

> Say to your assistant: "On the home page, at phone width (375 pixels), the 'Book a call' button runs
> off the right edge. Screenshot attached. It is fine on my computer. Fix it and tell me what caused it."

> Say to your assistant: "The console shows these red errors on the about page: [paste]. What do they
> mean in plain words, and fix them."

Good reports name one fault each. Five faults in one sentence get half fixed.

If your assistant can open the browser itself, it can do much of this before you look: see
[Let your assistant see the browser](let-your-assistant-see-the-browser.md).

## You are done when

- Every page looks right at phone width and computer width, and on your own phone.
- The console shows no red errors and the network tab shows no missing files.
- You have read every word and clicked every link.

## If it goes wrong

- **The preview will not load.** Ask the assistant to check that the preview is running and to give you
  the address again; a preview stops when its window is closed.
- **It looks right on your computer but not on your phone.** Your phone may be showing an older copy.
  Reload, or open the address in a private tab.
- **You cannot find the device toolbar.** Ask your assistant: "Which browser am I in, and how do I turn
  on phone view there?"
- **The errors are many and confusing.** Fix the first red error first; the others often follow from it.

## Related

- [Let your assistant see the browser](let-your-assistant-see-the-browser.md)
- [A checklist before you publish](a-checklist-before-you-publish.md)
- [Change your site safely: preview, publish, roll back](../your-first-website/change-your-site-safely.md)
- [Tell your assistant what good looks like](../design/tell-your-assistant-what-good-looks-like.md)
