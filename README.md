# The Product Builder's Library — ‏کتابخانهٔ سازندهٔ محصول‏

Bilingual (English / فارسی) interactive **knowledge-graph guides to 83 books** across **19 groups**. The library includes selections from Lenny Rachitsky's two-part *Essential books for product builders* and all [42 books most recommended by Lenny’s Podcast guests](https://x.com/lennysan/status/2127506882172731486).

‏کتابخانه‌ای دوزبانه با راهنمای خواندن و نقشهٔ دانش تعاملی برای ۸۳ کتاب در ۱۹ گروه.‏

## What's inside

Open **[`index.html`](index.html)** for the catalog. It opens with a centered-logo
header, and a **“Find my reading path”** wizard — answer three quick questions
(your seniority, what you want to get better at, and how much time you have) and it
builds a **sorted reading flow** from the library. On desktop it's a modal; on mobile
it's a bottom sheet.

Click any book to open its page. Each page is offline-ready and gives you:

- an **interactive radial knowledge graph** you click through
- the book taught in **5 learning stages**, from a short introduction to a deeper reading
- clickable nodes with explanations and examples, plus source links
- a **library navigation header** — jump home, step to the previous/next book, or open the **“All books”** overlay to reach any book by group
- an **EN / فارسی** language toggle and a **dark / light** theme toggle (both remembered across the whole library).

Open the **Atlas** from the catalog and select a category hub on the map or
search by title, author, or category. Selecting a book fits its category and
every directly related book on the map. Choose **Open book** for the reading
guide, or use the circular arrow to reset the map.

If a book helps you, buy it and read it.

Under the hood the pages share a single stylesheet and runtime (`assets/`), so each page ships only its **content** — see [Project structure](#project-structure) and [Editing & adding books](#editing--adding-books-the-cms) below.

## The 19 groups

1. **Communication** — Nobody Wants to Read Your Sh\*t · On Writing Well · Storyworthy · The Pyramid Principle
2. **Executing** — The Great CEO Within · Scaling People · The Goal · How to Measure Anything
3. **Strategy** — Good Strategy / Bad Strategy · Playing to Win · Working Backwards · 7 Powers · The Innovator’s Dilemma · Thinking in Systems
4. **Inspiration** — The Making of Prince of Persia · Build · Shoe Dog
5. **Managing** — High Output Management · The Making of a Manager · Radical Candor · High Growth Handbook
6. **Leadership** — Amp It Up · The 15 Commitments of Conscious Leadership · The Score Takes Care of Itself · Good to Great · Switch · The Hard Thing About Hard Things
7. **Product Success Rate** — The Mom Test · Escaping the Build Trap · Continuous Discovery Habits · Competing Against Luck · Hooked
8. **Product Org** — Empowered · Inspired · Thinking in Bets · Thinking, Fast and Slow
9. **Sales & Marketing** — Purple Cow · Obviously Awesome · Founding Sales · Monetizing Innovation
10. **Design** — Don't Make Me Think · The Design of Everyday Things · Refactoring UI · Sprint
11. **Taste & Craft** — The War of Art · The Work of Art · Creativity, Inc.
12. **Influence** — How to Win Friends and Influence People · Influence · Never Split the Difference
13. **Starting a Company** — The Lean Startup · Crossing the Chasm · Fall in Love with the Problem · Zero to One
14. **Career** — Great at Work · 7 Rules of Power · The Effective Executive · Range
15. **Happiness** — The Subtle Art of Not Giving a F\*ck · A Guide to the Good Life · Stumbling on Happiness · Man’s Search for Meaning
16. **Self Mastery** — Start with Why · The Art of Seduction · Surrounded by Psychopaths · The Way Forward · The Power of Now · Atomic Habits · Mindset
17. **Working with AI** — Co-Intelligence · Prediction Machines · Human + Machine · The AI Product Manager’s Handbook
18. **Delivery & Projects** — The Mythical Man-Month · The Phoenix Project · Scrum · Project Management for the Unofficial Project Manager · Project Management Absolute Beginner’s Guide · Shape Up
19. **Stories & Society** — Anna Karenina · The Three-Body Problem · The Power Broker · Pachinko

## How to use

Clone or download, then open `index.html` in any modern browser. Everything runs locally — no build step, no server, no dependencies (fonts load from a CDN when online).

```
git clone https://github.com/Behnamatefi/product-builders-library.git
cd product-builders-library
open index.html
```

The book pages load `assets/book.css` + `assets/book.js` by relative path, so they work straight from the filesystem — no server needed. (Fonts still come from a CDN when you’re online.)

## Project structure

```
├── index.html                 # catalog / landing page
├── graph.html                 # Atlas of books, groups, and relationships
├── assets/
│   ├── book.css               # shared styles for every book page
│   ├── book.js                # shared runtime — renders a page from its DATA (Book.mount)
│   ├── library.js             # generated book manifest (nav header + wizard)
│   ├── atlas.js               # generated Atlas data
│   ├── recommend.js           # "Find my reading path" wizard (modal / bottom-sheet)
│   └── recommend.css          # wizard styles
├── tools/
│   ├── migrate.js             # one-shot: legacy self-contained pages → shared-asset pages
│   ├── build-manifest.js      # (re)generate assets/library.js from the pages — idempotent
│   └── verify.js              # prove a migration is lossless vs the previous git commit
└── NN - Group/slug.html       # book pages, each with a thin shell and its DATA
```

Every book page is a thin shell that ends with:

```html
<div id="app"></div>
<script src="../assets/library.js"></script>
<script src="../assets/graph-camera.js"></script>
<script src="../assets/book.js"></script>
<script>Book.mount({ /* this book's DATA */ });</script>
```

All presentation lives in the two shared `assets/` files; the page carries only the
`DATA` object (hero/meta, the knowledge-graph nodes, the 5 stages, quotes, media, etc.).

## Editing & adding books (the CMS)

- **Edit a book** — open its `NN - Group/slug.html` and change the fields inside the
  `Book.mount({ … })` object. Nothing else to touch; the shared runtime re-renders it.
- **Restyle everything** — edit `assets/book.css` or `assets/book.js` once; every book page updates.
- **Add a book** — copy an existing page, swap in the new `DATA` (keep `meta.slug`,
  `meta.folder`, `meta.groupNum`, `meta.group`, `meta.book` accurate). Add its card to
  `GROUPS` in `index.html`, then rebuild the manifest and Atlas:

  ```
  node tools/build-manifest.js
  node tools/build-atlas.js
  ```

- **Tune the wizard** — book tags live in `assets/recommend.js` (`GROUP_TAGS` per group,
  `OVERRIDES` per book); edit them to reshape the suggested reading flow.

A full step-by-step for editing, adding books, and deploying is in
**[`docs/GUIDE.md`](docs/GUIDE.md)**.

## Credits

Created by **Behnam Atefi** — [LinkedIn](https://www.linkedin.com/in/behnamatefi/).
Book selection draws on *Essential books for product builders* and recommendations from Lenny’s Podcast guests.
