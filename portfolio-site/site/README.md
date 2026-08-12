# Portfolio Site — Deployment & Evidence Guide

## 1. Deploy to GitHub Pages (your usual workflow)

```bash
# from inside this folder
git init
git add .
git commit -m "Portfolio site: home, about, contact"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then: **Repo → Settings → Pages → Source: `main` branch → `/ (root)` → Save.**
Your live URL will be:
`https://<your-username>.github.io/<repo-name>/`

(If you already have a repo from the Fork-Clone-Push-Pages workflow, just copy
`index.html`, `about.html`, `contact.html`, and the `css/` folder into it,
commit, and push.)

## 2. W3C Validator evidence

Once the site is live:
1. Go to https://validator.w3.org/nu/
2. Enter your live URL (do this for **all three pages**: index.html, about.html, contact.html)
3. Screenshot the "Document checking completed. No errors or warnings" result for each page.
   (Warnings are fine per the rubric — only errors count against you.)

If you'd rather test before deploying, use https://validator.w3.org/#validate_by_upload
and upload each `.html` file directly.

## 3. Responsive evidence

1. Open the live site (or the local file) in Chrome.
2. Press `F12` → click the device toolbar icon (or `Ctrl+Shift+M`).
3. Take a screenshot at a mobile width (e.g. 375px, "iPhone SE") — note the
   **hamburger nav**, single-column hero, and stacked project cards.
4. Switch to a desktop width (e.g. 1280px) — take a screenshot showing the
   **horizontal nav**, side-by-side hero, and 3-column project grid.
5. Do the same for About (stacked vs. 2-column) and Contact (stacked vs.
   2-column) if you want extra coverage.

This shows a genuine **structural** change between breakpoints, not just a
resized version of the same layout — which is what the rubric is checking for.

## 4. The four "extras" (enhancements) — for your write-up

1. **CSS Grid layout** — the featured-projects gallery and the about/contact
   sections use `display: grid` with different `grid-template-columns` per
   breakpoint (1 column on mobile, 2–3 on desktop).
2. **CSS-only responsive navigation** — the mobile hamburger menu is built
   entirely with the checkbox-hack technique (`.nav-toggle:checked ~ .nav-links`)
   — no JavaScript required.
3. **Custom Google Font pairing** — IBM Plex Mono (headings/labels, a
   "terminal" voice fitting a developer/trader) paired with IBM Plex Sans
   (body copy), loaded via Google Fonts.
4. **CSS animations & micro-interactions** — a blinking terminal cursor
   (`@keyframes blink`), hover-lift + shadow on project cards, and a button
   hover animation — all respecting `prefers-reduced-motion` for
   accessibility.

## 5. Well-styled / images

- Design system: dark navy (`#1b2a4a`) + belt-gold accent (`#c99a3b`) on a
  cool light background, mimicking a trading-terminal aesthetic that ties
  directly to the portfolio owner's projects.
- Every image has descriptive `alt` text and is directly relevant to the
  content next to it (project screenshots, profile photo) — not decorative
  filler.
