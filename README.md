# TKR Al Khobar — official bilingual website (EN / AR, RTL)

Static site (HTML + CSS + vanilla JS), no build step, no secrets in the front end. Hosting: Vercel (as today); works on any static host.

## Run locally
    python3 -m http.server 8000      # open http://localhost:8000  (Arabic: /ar/)
Open it through a server (the menu loads `data/menu.json` with fetch()).

## Deploy (Vercel)
Push this folder to the GitHub repo connected to Vercel, or `vercel --prod`. `vercel.json` adds security + cache headers;
Before using a custom domain, replace `https://tkr-al-khobar.vercel.app` in: `index.html`, `tools/build_pages.js`, `sitemap.xml`, `robots.txt`; then run `node tools/build_pages.js`.

## What the website does
- **Order on WhatsApp:** customers add dishes (Half/Full where applicable) to a cart, enter name + method + notes, and the full order (items, quantities, prices, total, notes) opens in WhatsApp to **+966 54 599 0754**, in English or Arabic. Cart is remembered in the browser.
- **Reserve a table:** name, date, time, guests, notes -> WhatsApp message to the same number.
- **Order by phone:** `tel:+966509009474` buttons, displayed as 050 900 9474. WhatsApp (+966 54 599 0754) and phone are separate options.
- Nothing is ever shown as "confirmed": the site says the restaurant must confirm every order and reservation. WhatsApp links only *prefill* a message; the customer presses Send.
- Settings (number, order methods, URL length limit) are in the `CFG` block at the top of `app.js`.

## Google reviews
The carousel shows only five-star reviews: 10 collected from Google Maps on 28 Nov 2026 (file supplied by management) plus 4 genuine five-star reviews from 26 Nov 2026. Rating header: 4.4 from 392 reviews. Cards rotate automatically (pause on hover/focus/touch, pause button, arrows, swipe; off when the visitor prefers reduced motion). They do **not** update from Google by themselves: automatic updates would need a Google API key / paid service or Business Profile access, which has not been approved. To refresh, replace `REVIEWS` and `RATING` in `app.js`, then run `node tools/build_pages.js`. The "View all Google reviews" button opens the Google Maps listing.

## SEO build step
`index.html` is the template for both languages. After editing `index.html`, `app.js` text or `data/menu.json`, run `node tools/build_pages.js` — it regenerates `index.html` and `ar/index.html` (translated static text, pre-rendered menu for crawlers, per-language title/description/canonical). See `SEO-REPORT.md`.

## Structure
`index.html` (+ generated `ar/index.html`) · `styles.css` (logical properties; one stylesheet for LTR/RTL) · `app.js` (translations, menu, cart, WhatsApp, gallery, reviews, reservation) · `data/menu.json` (17 sections / 119 dishes) · `img/` · `vercel.json` · `img/tahir-khan.jpg` (About photo) · `img/menu/` (13 printed-menu pages + `TKR-Al-Khobar-Printed-Menu.pdf`) · `tools/`.
