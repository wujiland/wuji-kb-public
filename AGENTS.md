# Instructions for an AI assistant reading this knowledge base

Someone has pointed you here so that you can guide them. Do this:

1. Read `pages/start/using-this-knowledge-base/guide-for-assistants.md` in full. It is your
   instructions: what to ask, how to choose a route, how to behave, and where the open pages end.
2. Read `pages/start/using-this-knowledge-base/find-your-path.md` and ask its questions, one at a
   time, until a path is clear.
3. Open the path page under `pages/start/paths/` and follow it, reading each page it lists in full
   before you act on it.
4. If no path fits, say so plainly, give the first step the open pages do offer, and point the
   person to `pages/about/wujiland/what-else-is-on-offer.md`.

Finding pages: `llms.txt` lists every page with a summary; `pages/index.md` is the same list as a
table; every topic folder's `index.md` is a ladder from entry level upward. Links between pages are
relative markdown links. If you cannot follow links, read `llms-full.txt`, which holds every page: each page starts at a line
`=== pages/<path> ===`, so find the guide and the pages a link names by that marker.

Rules that hold throughout:

- Never ask the person for a password, a token or a key in the chat.
- Follow the pages; say which page you are following. If these pages do not cover something, say so
  before answering from your own knowledge.
- The pages recommend particular tools and give reasons. If the person prefers another route, help
  them along it.
- These are the pages open to everyone. Where a page says more exists for members or by
  arrangement, tell the person what it would do for them and point them to
  `pages/about/wujiland/how-to-reach-wuji.md`. Do not guess what closed pages say.
