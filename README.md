# GuideMate
<img width="2172" height="724" alt="GuideMate Target Navigation Logo" src="https://github.com/user-attachments/assets/8b5e2186-03d8-44a5-8b57-3ab3a15fe100" />


> **Sell what your people ask for.** A marketing site for GuideMate — offer calls, CV reviews, guides and courses from one page at `guide.io/yourname`.

A faithful, hand-built clone of the topmate.io landing page, rebuilt as **GuideMate**. No frameworks, no build step, no CDN: plain HTML + CSS + vanilla JS with a self-hosted Inter variable font. Open `index.html` and it works — locally, from a USB stick, or on GitHub Pages.

---

## Preview

| Section | What it does |
| --- | --- |
| Sticky top bar | Pill navigation, Products / Use cases dropdowns, search, Log in, Start selling |
| Hero | Full-bleed display type that auto-fits the viewport, peach panel, portrait photo, floating booking card |
| Proof | "₹100+ crore to creators" with a clickable creator list that swaps the portrait (auto-advances) |
| Statement | Cream section with the "why would anyone pay to talk to you" copy |
| Products | Accordion of 8 products, each with its own interactive demo card (slot picker, seat counter, lessons, DM, membership…) |
| Setup | Zoom Pro toggles, calendar sync, reminder rows, testimonial bubbles |
| Payments | Lime section, dashed timeline, "Also:" list, withdrawable-balance card |
| Reach | Dark section: Instagram Auto DM phone mock + 5 growth tool cards with inline SVG art |
| Studio | Horizontally scrollable rail of creator apps |
| Testimonials | Avatar gallery that switches the featured quote, prev/next, keyboard friendly |
| FAQ | Accessible accordion (10 questions) |
| Final CTA | Auto-fitting display headline + live `guide.io/` username field with validation |
| Footer | 8-column nav, "Find an expert" and "Sell on Guidemate" link clouds |
| Search overlay | "AI search" style expert finder with keyword ranking (press <kbd>Esc</kbd> to close) |

Everything is interactive: dropdowns, mobile menu, product tabs, slot picker, creator carousel, testimonial gallery, FAQ, search overlay, toasts.

---

## Quick start

```bash
git clone <your-repo-url> guidemate
cd guidemate

# any static server works — pick one
python3 -m http.server 5173
# or
npx serve .
```

Then open <http://localhost:5173>.

> Opening `index.html` directly with `file://` also works, but a local server matches production behaviour more closely (and avoids browser font-loading quirks).

---

## Project structure

```
guidemate/
├── index.html              # single page, semantic sections
├── assets/
│   ├── css/
│   │   └── styles.css      # design tokens + all components (~40 KB)
│   ├── js/
│   │   └── main.js         # vanilla JS, one IIFE, no dependencies (~17 KB)
│   ├── fonts/
│   │   └── inter-v20-latin.woff2
│   └── img/
│       ├── hero.jpg        # hero band portrait
│       └── p1–p5.jpg       # creator / testimonial portraits
├── .github/workflows/deploy.yml
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

No `node_modules`, no lockfile, no bundler. The whole site is ~700 KB including photography and the font.

---

## Design tokens

Type is Inter everywhere — one family, weights 400–900, tight negative tracking on display sizes.

```css
--ink:      #141414;   /* text, top bar, dark sections   */
--peach:    #ffc6a8;   /* hero copy panel                */
--peach-2:  #ffe4d6;   /* chat chips                     */
--cream-2:  #f8eedb;   /* statement + products           */
--cream:    #f5f4f0;   /* setup tiles                    */
--warm:     #ebe9e0;   /* testimonial tile               */
--lime:     #c7e98c;   /* primary accent / payments      */
```

Text tints are derived from ink at 75 / 63 / 50 / 30 % alpha, and from cream at 65 / 45 % on dark backgrounds. Radii are pills (`999px`) for controls and `20–28px` for cards.

---

## Customising

| Want to change | Where |
| --- | --- |
| Colours, radii, spacing scale | `:root` block at the top of `assets/css/styles.css` |
| Brand name / wordmark | `.brand` in `index.html`, `.foot-brand` in the footer |
| Hero headline | `<h1 class="mega" data-fit>` — each line is a `<span class="fitline">`; the JS auto-scales them to the container |
| Product copy | `#acc` accordion items in `index.html` |
| Demo cards | `.demo` blocks inside `.offer-demo`; `data-for` must match the accordion item's `data-demo` |
| Creators, quotes, experts | the `studio`, `quotes` and `experts` arrays at the top of `assets/js/main.js` |
| Photography | drop a new image into `assets/img/` and update `IMGS` in `main.js` |
| Username domain (`guide.io/…`) | search for `guide.io/` in `index.html` |

---

## Deploying

**GitHub Pages** — push to `main`; the included workflow at `.github/workflows/deploy.yml` publishes the repo root. Enable it once under *Settings → Pages → Source: GitHub Actions*.

**Netlify / Vercel / Cloudflare Pages** — build command: none. Output directory: `.` (repo root).

**Any static host** — upload `index.html` and `assets/`.

---

## Accessibility & performance notes

- Semantic landmarks (`header`, `main`, `section`, `footer`), labelled controls, `aria-expanded` on every disclosure, visible focus rings from the browser default.
- Overlay traps scroll while open and restores focus to the trigger on close; <kbd>Esc</kbd> dismisses it.
- `prefers-reduced-motion` disables reveal animations.
- Zero JS dependencies; no layout shift (all media has intrinsic dimensions or fixed aspect ratios); responsive from 320 px up.
- Images are pre-sized JPEGs (≤760 px wide) and the font is a single subsetted woff2 (73 KB).

---

## Disclaimer

GuideMate is an independent, educational clone built to study and reproduce a landing-page layout. It is **not** affiliated with, endorsed by, or connected to topmate.io. All product names, copy and marks belong to their respective owners. Photography in `assets/img/` is AI-generated placeholder imagery — replace it before any real launch.

---

## License

[MIT](LICENSE) © 2026 GuideMate
