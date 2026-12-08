# Audit Addendum — Technical Correction After Source Inspection

Date: 2026-12-08. This note refines two conclusions in `cargadgetfinds-seo-audit.md` after inspecting the page scripts and data blocks (the audit itself ran against raw HTML, which does not execute JavaScript).

## Corrections

1. **Product catalog size.** The raw-HTML audit counted only 3 static "editor's pick" Amazon links per list page. In fact, each list page and the hub embeds a 60-row data block (`<script type="text/plain" id="productData">`) that JavaScript renders into product cards with image, category, price, rating and review count. The "60+ products" claim corresponds to these rendered rows.
2. **Affiliate link construction.** Rendered cards use `amazonLink(asin)`, which builds `https://www.amazon.com/dp/<ASIN>?tag=goodealneed04-20&linkCode=ogi&th=1&psc=1`, and the CTA sets `rel='nofollow noopener sponsored'`. The tag and sponsored attributes were already in place on live list pages.
3. **Images.** Product images exist as Amazon CDN URLs in the data block and are inserted into cards by JS; raw HTML has no `<img>` tags.

## Why this still mattered (residual problems the enhancement pass fixed)

- **JS-only rendering risk:** crawlers and previews see raw HTML first; product links, images, ratings and prices were absent without script execution. The package adds a server-readable static reference list (`sp-card` grid, 60 entries on each of the three catalog pages) plus `ItemList` JSON-LD built from the real rows.
- **Thin per-product detail remains:** data rows give title, category, optional price, image, rating and review count, but no per-pick specs, pros/cons, use-case fit, or editorial verdict. The expanded templates add that structure for fills with real research.
- **Hub page (`car-electronics.html`) previously had no static affiliate anchors in raw HTML;** its 60 rows now appear in the static list with tagged direct links.
- **Content-depth gaps unchanged by code:** blog word counts, E-E-A-T author identity, backlinks and long-tail coverage still require the checklist and playbook work.

## Net effect

The site's technical foundation was stronger than the raw-HTML audit suggested; the main ranking constraints are now: (a) making the catalog crawlable in raw HTML (done in this package), (b) deepening editorial value per product, (c) keyword targeting at long-tail level, and (d) off-site authority over time.
