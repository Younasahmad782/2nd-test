# SEO report — TKR Al Khobar (no ranking guarantees)

## Already in place (inspected, kept)
Separate EN (`/`) and AR (`/ar/`) pages, hreflang (en, ar, x-default), canonical URLs, sitemap.xml, robots.txt, Restaurant JSON-LD, responsive layout, lazy-loaded images with width/height, one H1, skip link, alt text.

## Improved in this round
- English and Arabic pages now contain their real translated text and the full menu (119 dishes, names + prices) as static HTML, so crawlers do not depend on JavaScript. Previously some static text was placeholder.
- Per-language title, meta description, canonical, og/twitter tags; added og:image size, twitter title/image, hero image preload.
- Crawlable language link in the footer (`/` <-> `/ar/`); sitemap now has lastmod.
- Structured data: added @id and a ReserveAction (WhatsApp +966545990754). Existing verified data kept: name, address, phone, hours (Daily 12:00-01:00, from Google Maps), geo, menu URL, sameAs incl. tkrrestaurants.com. No rating markup (self-served review markup is not eligible for rich results).
- Heading hierarchy fixed (review names h3 under the h2). Google reviews button: "View all Google reviews" -> the existing Google Maps listing link from the project.
- Removed the Google API code path and notices; calling uses only 050 900 9474 (tel:+966509009474, also the JSON-LD telephone) and WhatsApp uses only +966545990754 (checked).

## Checked (automated, local)
Internal links/assets all exist; JSON-LD parses; hreflang/canonical reciprocal; no horizontal scroll at 320-1366 px; no console errors.
Not run: Lighthouse/PageSpeed, Google Rich Results test, external link check (no internet in my environment).

## Needs external access / management
1. Google Search Console: verify the domain, submit `/sitemap.xml`, request indexing of `/` and `/ar/`.
2. Google Business Profile: make name, address, phone, hours, website URL and category match this site exactly; link the profile to the site.
3. Confirm the Google Maps reviews link opens the TKR Al Khobar listing (taken from the project; I could not open it from here).
4. Hours (from Google Maps only), the real custom domain (replace `tkr-al-khobar.vercel.app` in index.html, sitemap.xml, robots.txt, tools/build_pages.js, then `node tools/build_pages.js`).
5. The printed-menu pages show 050 900 9474 for reservations, which matches the calling number.

## Update (28 Nov 2026)
About photo has descriptive alt text (EN/AR); phone updated; reviews text now includes 14 five-star reviews in crawlable HTML only after JS (cards are rendered by app.js); printed menu PDF added at /img/menu/TKR-Al-Khobar-Printed-Menu.pdf.
