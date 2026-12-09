# larkdoula.com

Plain HTML site for Lark Doula, hosted on GitHub Pages. No build step: what is in this folder is the website.

## What's here

| File | Page |
|---|---|
| `index.html` | Home, including Meet Amanda (`/#about`), Services & Pricing (`/#services`, packages at `/#packages`), and the FAQ (`/#faq`, with the high-risk pregnancy answer at `/#high-risk`) |
| `nicu-doula.html` | NICU doula page (`/nicu-doula`) |
| `resources.html` | Community Resource Guide (`/resources`) |
| `contact.html` | Contact (`/contact`): the booking calendar (a Google Calendar appointment schedule embedded at `#book`), email and phone, and the message form |
| `studies.html` | Studies from My Posts (`/studies`): the studies cited in Instagram and Facebook posts, linked from the Instagram bio. Not in the menu or footer. Newest first; each entry has the post's first image (400 px square, `images/study-*.jpg`) |
| `research/index.html` | Doula, PhD research library (`/research`) |
| `research/waterbirth.html`, `research/doula-evidence.html` | Articles |
| `privacy.html` | Privacy notice (`/privacy`), linked from the footer |
| `js/site.js` | Sends phone, email, Reach Out, Book a Free Call, message-form, and Kit download sign-up events to Google Analytics |
| `css/style.css` | All colors, fonts and layout. The palette is the list of variables at the top. |
| `images/` | Photos and logo (see `images/README.md`) |
| `home.html` | Sends the old Google Sites address `/home` to the home page |
| `nextsteps.html` | Sends the old Google Sites address `/nextsteps` (a walking club page) to the home page |
| `about.html` | Sends the old address `/about` to the Meet Amanda section of the home page |
| `services.html` | Sends the old address `/services` to the Services & Pricing section of the home page (moved there 2026-11-21) |
| `high-risk-pregnancy-doula.html` | Sends the old address `/high-risk-pregnancy-doula` to the high-risk answer in the home page FAQ (moved there 2026-11-21) |
| `milwaukee-resources.html` | Sends the old Google Sites address `/milwaukee-resources` to the Resource Guide |
| `404.html` | "Page not found" page |
| `sitemap.xml`, `robots.txt` | Help search engines find every page |

## Editing

- **Text, prices, resources:** open the page's `.html` file, find the text, change it, save. Comments like `<!-- To change a price… -->` mark the common spots.
- **After changing `css/style.css` or `js/site.js`:** raise the `?v=` number on the two lines that load them near the top of every page (search all files for `?v=`). Otherwise returning visitors may briefly see the old styling.
- **Menu on phones:** on narrow screens the header is pinned but slides away while scrolling down and comes back on scrolling up (`.nav-hidden`, set by `js/site.js`). On the home page the menu underlines the section being read.
- **Menu and footer** are repeated in every page, so a menu change has to be made in each file. The menu is Home, Meet Amanda, Services, NICU Support, Resources; the Contact button sits on its own in the header's top corner (`header-contact`), not in the menu list. The page you're on gets `aria-current="page"` on its menu link (or on the Contact button, on the Contact page).
- **Google Analytics** loads after the page has appeared, from one small loader script just above `</head>` in every page; the `gtag` setup lines stay in the GA block so events from `js/site.js` queue until GA arrives. Moved there 2026-10-28 because it and the Meta Pixel were slowing the first photo on phones (PageSpeed mobile 66). The loader skips the script for automated browsers (`navigator.webdriver`, or a user agent naming HeadlessChrome, Lighthouse, bot, crawl, or spider), so data-center bots such as Council Bluffs aren't counted (added 2026-11-02). The Meta Pixel (added 2026-10-18) was removed from every page on 2026-12-06: Meta restricts website tracking for health businesses, so it reported nothing. The privacy notice describes Google Analytics and the Kit sign-up; keep them in step. New pages need the GA block and the loader.
- **Home page photos** use `<picture>` with phone-sized WebP and JPG copies (`amanda-outdoor-480`, `-900.webp` in the hero; `amanda-headshot-480`, `-900.webp` in Meet Amanda). `amanda-headshot-face.jpg` is the close round crop used on the NICU quote and the research author boxes. If a photo is replaced, remake its copies. Client photos (`client-birth-ball`, `client-living-room`, `client-hospital`) and the NICU stock photos (`nicu-parents`, `nicu-dad`) are 700px squares shown as taped polaroids.
- **Search result text:** each page's `<title>` and `<meta name="description">` near the top are what Google shows. Every page (except 404) also has `<meta name="robots" content="max-image-preview:large">`, which lets Google show a larger picture beside the result (added 2026-12-05); new pages need it too. The site icon is `images/icon.png` (plus `apple-touch-icon.png` and `/favicon.ico`), linked in every page's head.
- **Prices and FAQ** (in the home page's Services & Pricing and FAQ sections) also appear in the "Structured data" blocks near the top of `index.html`. Change both places.
- **Package prices appear only in the home page's Services & Pricing section** (and its structured-data block). NICU support shows one starting price ("From $270") and the $60 hourly rate there only, repeated in that structured-data block and in the NICU page's structured data ("minPrice": "270"); the NICU page text carries no prices. The **hospital list** appears on `nicu-doula.html` and in the home page FAQ. Search all files for the old text when you change either.
- **Text sizes (2026-10-28):** the "Type scale" block at the end of `css/style.css` sets every text size. Use one of its six sizes (label, small, body, nav, h3, h2) instead of adding a new size; menu links stay one step larger than body text.
- **Style notes (2026-10-28):** `.package-note` is the bordered note in a Services package column ("None of these fit?"); `.package-fit` is an old style for a small italic note in a package card (no longer used; package intros are plain paragraphs under the heading). `.faq-label` is the small heading inside an FAQ answer. `.cred-list` is the credentials list in the home page's Meet Amanda card. Bands (`.band`) use the lighter green so they don't run into the dark-green footer. In the Resource Guide, every other category (`.resource-group`) gets a full-width sand background automatically, so new sections need no extra class.
- **Email sign-up (2026-12-06):** the Kit form on `birth-hospital-questions.html` (form 10293237) is Kit's embed without its style block; its look is `.hq-signup` and the post-it `.hq-postit` in `css/style.css`. Kit's script (`f.convertkit.com/ckjs/ck.5.js`) loads only on that page. Form settings (success message, confirmation email, download) are changed in Kit, not here.
- **New article:** copy `research/waterbirth.html`, edit it, add a card to `research/index.html`, and add a line to `sitemap.xml`.

## Redesign styles (2026-11)

The end of `css/style.css` holds the 2026-11 redesign: fluid scaling (text never below about 17px; one column below 47.5rem), taped polaroids (`.taped`, `.tape`), the speckled texture on `.sand` sections, soft shapes (`.blob`), the larks watermark (`.birds-mark`, and on every `.page-hero`), the handwritten font (`.hand`, `.hand-name`, `.stage-name`, Dancing Script), the taped note with the gold button (`.note-card`, `.gold-btn`), and layout pieces for inner pages (`.split-grid` with `.photo-left` / `.photo-right`, `.wrap.w-48` to `.w-62` for narrower sections, `.stage-path`, `.big-quote`, `.two-even`). Page-specific layouts are scoped and come after that: the NICU page (`.nicu-page`: roomy bands, `.dark-band` (now a soft speckled blue), `.circled` for the hand-drawn gold circle around a word, `.stage-wrap` with the taped note in the timeline's empty lower left), the loss page (`.loss-page`: one centered column, `.soft-list`), and the Resource Guide (`.res-band` and `.res-grid` for each category, `.res-jump` for the category bar that follows the scroll; a short script at the bottom of `resources.html` keeps the bar under the header and fills in the current category, and below 64rem the links become a "Jump to" dropdown). Plain side photos (`.plain-pic.pic-side`, `.hero-pic`) get an offset blue shadow. Some leftover mockup rules (`.stack-card`, `.offer-grid`, `.help-grid`, `.svc`) are unused and can go.

## Preview on your computer

```bash
python3 preview.py
```

Then open http://localhost:8000. The preview tells the browser not to keep saved copies, so it always shows the current files. In the Claude app, the `redesign` preview (port 8006) runs the same script on a fresh address.

GitHub Pages serves `main` at www.larkdoula.com (custom domain set in the repository's Pages settings; `CNAME` holds it). Anything merged to `main` is live within a few minutes.
