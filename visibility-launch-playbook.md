# Visibility Launch Playbook — CarGadgetFinds

Purpose: take the technical/content package from "files ready" to "indexed and ranking". Includes the rules that keep your Amazon Associates account safe.

## 1. Blockers vs fixes (what this package already addresses)

| Why the site was invisible | Fix in this package |
|---|---|
| No robots.txt; sitemap missing 5 pages; no lastmod | New `robots.txt`; rebuilt `sitemap.xml` (13 URLs + dates) |
| No canonical tags; long/duplicate OG tags; no favicon/social image | Canonicals sitewide; unique OG tags; `favicon.svg`; `og-default.jpg` |
| Product catalog rendered only by JavaScript (crawlers see fewer links/images in raw HTML) | Static HTML reference list of all 60 products per list page + ItemList schema |
| No Breadcrumb/FAQ/Product schema | Validated BreadcrumbList, FAQPage, ItemList, Article, Organization schema |
| Weak internal link flow (list pages didn't link to blog posts; hub lacked blog links) | Related-guides blocks on list pages; hub blog grid; blog cross-links; branded 404 |
| Competitive head terms for a new domain | Long-tail keyword plan (section 4); tiered template structure |
| No off-site trust signals | Link-building actions (section 6) |

## 2. Launch sequence

### Day 1 — deploy
1. Upload the package to the GitHub Pages repo (README has exact steps); enable **Settings → Pages → Enforce HTTPS**.
2. Verify live: `curl -I https://cargadgetfinds.com/robots.txt` → 200; open a list page view-source and confirm canonical, `sp-card` static list and JSON-LD blocks.
3. Run the [Rich Results Test](https://search.google.com/test/rich-results) on `/best-dash-cams.html` → Breadcrumbs + FAQ + ItemList should be eligible.
4. Confirm the 3 real buy links still carry `?tag=goodealneed04-20...` after upload (click one; the Amazon URL must show your tag).

### Day 2 — search console
5. Google Search Console → **Sitemaps** → submit `sitemap.xml`.
6. **URL Inspection** → request indexing for: `/`, `/car-electronics.html`, 3 list pages, then 5 blog posts.
7. Add **Bing Webmaster Tools**, import/re-submit the same sitemap (Bing powers other surfaces and some browsers).
8. Read the **Pages** report; record any "Not indexed — reason" rows.

### Weeks 1–4 — monitor and reinforce
9. Recheck the Pages report weekly. Common states and fixes:
   - *Discovered – not indexed*: add more internal links to that URL; ensure it is reachable within 2 clicks from the homepage.
   - *Crawled – currently not indexed*: usually low trust/value; expand the page's unique content and build 2–3 inbound links.
   - *Alternate page with proper canonical*: confirm your canonical points to the desktop/https version you want.
10. Check **Performance** after ~2 weeks for impressions even without clicks; note rising queries.
11. Publish one long-tail piece every 1–2 weeks per section 4; link it from a related list page.

### Ongoing rhythm
12. Refresh product lists on the promised 2-week cycle: update prices/ratings, rotate picks, set a visible "Last updated" date and bump `<lastmod>` in the sitemap.
13. Re-test schema after every content change; keep affiliate links on indexable pages (never `noindex` commercial pages).

## 3. What to expect (new-site reality)

- New affiliate domains commonly take **weeks to a few months** before head-term impressions; long-tail informational pages can appear sooner.
- Ranking requires three signals together: crawlable/indexable technical foundation (this package), genuinely useful content (templates/checklist), and off-site trust (section 6).
- Do not judge failure on rank position before pages show "Indexed" in GSC.

## 4. Keyword plan (long-tail first — where a new site can win)

| Page | Primary target | Supporting long-tail queries |
|---|---|---|
| best-dash-cams.html | best dash cam 2026 | dash cam for rideshare under $100; 4K dual dash cam with parking mode; dash cam best night vision; dash cam for truck; 3-channel cabin camera Uber |
| best-backup-cameras.html | best backup camera 2026 | wireless backup camera no lag; backup camera for truck long range; backup camera for trailer RV; backup camera easy install DIY |
| best-body-armor.html | best car body armor / exterior protection | fender flares for Toyota Tacoma; door sill protectors anti-scratch; corner guards for truck bed; clear bra PPF for daily driver |
| hub (car-electronics.html) | trending car accessories Amazon | car tarp heavy duty waterproof; license plate frame hardware; ratchet straps for cargo; bungee cords for car |
| blog-dash-cam-mistakes.html | dash cam mistakes to avoid | common dash cam errors; why my dash cam footage missing |
| blog-how-to-choose-dash-cam.html | how to choose a dash cam | dash cam resolution guide; 2K vs 4K dash cam; hardwire kit vs cigarette plug |
| blog-car-accessories-worth-buying.html | best car accessories under $50 | cheap useful car gadgets; must-have car accessories new driver |
| blog-10-must-have-car-accessories.html | car accessories every driver needs | first car accessories checklist; gifts for new drivers |
| blog-winter-car-care-guide.html | winter car care tips | cold weather car accessories; snow car cover; battery tender winter |

Rule: one primary keyword per page, in H1, intro, one H2, image alt and internal anchor text.

## 5. Amazon link protection & compliance (keep the account safe)

1. **Direct links only.** Every affiliate URL must stay a direct Amazon link:
   `https://www.amazon.com/dp/ASIN?tag=goodealneed04-20&linkCode=ogi&th=1&psc=1`.
   Never wrap them in a redirect plugin, URL shortener, or your own `/out/` mask — Amazon Associates prohibits cloaking/obscured redirects, and clicks can be rejected.
2. **Keep the tag on every link.** New pages, new picks, schema URLs — append `tag=goodealneed04-20`. The package builds links this way; reuse the same builder pattern.
3. **Keep the link attributes:** `rel="nofollow noopener sponsored"` and `target="_blank"` on every affiliate anchor (already applied to live and generated links). This is Google's sponsored-link guidance and prevents PageRank leakage.
4. **No invented data.** Only real ASINs, prices, ratings and review counts appear in HTML or Product/ItemList schema. Placeholder slots in templates must be filled with real listings before publishing; remove any `B0XXXXXXX` before launch.
5. **Disclosure stays visible** on every page with buy buttons (footer disclaimer + About page), as required by the Associates Agreement and FTC guidance.
6. **Keep commercial pages indexable.** Never add `noindex`/`nofollow` robots to list pages or disallow them in `robots.txt`; the package disallows nothing.
7. **No incentivized or misleading promotion:** no "buy now only today" fake urgency, no guaranteed price claims, no stock claims; label prices "as of <date>; check Amazon for live price".
8. **Images:** Amazon CDN product images are acceptable within editorial reviews; use descriptive alt text; do not hotlink brand logos misleadingly.
9. **Quality over quantity:** Google's link-spam and helpful-content systems penalize thin affiliate pages; the templates enforce specs/pros-cons/real guidance per pick.
10. **Per refresh:** click 2–3 buy links to confirm the tag survives (URL contains `tag=goodealneed04-20`) and the ASIN resolves.

## 6. Off-site authority (~30–60 minutes/week)

- **Profiles:** Pinterest board ("Car gadgets tested"), YouTube channel/playlist with short install/review clips, Reddit profile in relevant communities (r/Dashcam, r/Trucks, r/CarTalkUK etc.), a Linktree-style link page.
- **Genuine answers:** Reddit/Quora questions like "best dash cam for Uber?" — answer helpfully, link the matching guide when it truly helps; never spam every thread.
- **Outreach:** list-building roundups ("best dash cams 2026") — offer tested data; contact small car blogs for swap/review mentions.
- **Content feeds:** syndicate blog posts to Medium/LinkedIn with a canonical link back; consistency matters more than volume.
- Avoid low-quality directory submissions and paid link networks — they risk penalties and violate program policies.

## 7. Monthly measurement

- GSC **Pages**: indexed count trend; resolve new error rows.
- GSC **Performance**: impressions, clicks, average position per query; add rising long-tail queries to content plan.
- Affiliate reports: clicks, sessions, conversion; which pages send the most qualified traffic — expand those categories.
- Core Web Vitals: watch LCP/INP in GSC once indexed (pages are lightweight; static cards keep it fast).
- Backlink profile: note new referring domains weekly.

## 8. Package file map

- `pages/` — 13 patched HTML files (canonicals, OG, schema, internal links, static product lists)
- `templates/` — expanded dash-cam, backup-camera and body-armor page shells (real ASINs prefilled)
- `robots.txt`, `sitemap.xml`, `favicon.svg`, `og-default.jpg`, `404.html`
- `content-upgrade-checklist.md` — product data, images and E-E-A-T tasks
- `audit-addendum.md` — note correcting the raw-HTML audit after discovering the JS catalog
