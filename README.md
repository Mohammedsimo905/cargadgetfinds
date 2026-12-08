# CarGadgetFinds — SEO Fix & Visibility Package

Ready-to-deploy fixes plus growth templates generated from the live audit (2026-12-08). Page body copy was not rewritten; the package fixes crawlability, metadata, structured data, internal linking, affiliate-link hygiene, and supplies expansion templates.

## File map

```
cargadgetfinds-seo-fix/
├── robots.txt                          # NEW (live site returned 404)
├── sitemap.xml                         # REBUILT — 13 URLs with lastmod (was 8, no dates)
├── favicon.svg                         # NEW brand mark
├── og-default.jpg                      # NEW 1200×630 social sharing banner
├── 404.html                            # NEW branded not-found page with nav back home
├── pages/                              # patched drop-in replacements (same filenames)
│   ├── index.html
│   ├── car-electronics.html             # hub + static 60-product list + ItemList
│   ├── best-dash-cams.html              # static 60-product list + FAQ/Breadcrumb/ItemList
│   ├── best-body-armor.html             # static 60-product list + FAQ/Breadcrumb/ItemList
│   ├── best-backup-cameras.html         # related links + ItemList(3 real ASINs)
│   ├── about.html / contact.html / privacy-policy.html
│   └── blog-*.html (5 posts) + related-reads cross-links
├── templates/                          # expansion shells — DO NOT publish as-is (see note)
│   ├── best-dash-cams-expanded-TEMPLATE.html
│   ├── best-backup-cameras-expanded-TEMPLATE.html
│   └── best-body-armor-expanded-TEMPLATE.html
├── content-upgrade-checklist.md        # product data, images, E-E-A-T, keyword tasks
├── visibility-launch-playbook.md       # GSC/Bing launch plan, keyword plan, compliance rules
├── audit-addendum.md                   # correction: JS-rendered 60-product catalog
└── README.md                           # this file
```

## What changed in `pages/`

**Technical metadata**
- Canonical tags on all 13 pages (were missing sitewide).
- Titles shortened (96/88-char titles removed; all ≤66 chars); descriptions trimmed ≤151 chars.
- Unique `og:title` / `og:description`, added `og:url`, `og:image`, `twitter:card`; fixed duplicated boilerplate OG text; added missing OG tags.
- `favicon.svg` + `theme-color` on every page.

**Crawlability & rich results**
- Static HTML reference list of all 60 real products on each catalog page (`sp-card` grid): linked titles, images with alt text, category badges, ratings/review counts, prices where present. Product links are visible without JavaScript.
- `ItemList` JSON-LD from real data (60 items on catalog pages; 3 on backup-camera page).
- `BreadcrumbList` + `FAQPage` schema on list pages; `Article` schema on blog posts; `Organization`/`WebSite` on homepage.

**Internal linking**
- Related-guides blocks on every list page linking to relevant blog posts and sibling list pages.
- Hub page links out to all five blog posts in addition to the three list pages.
- Blog pages cross-link to sibling guides and list pages.
- Branded `404.html` with links back to main sections.

**Amazon link protection (verified, not altered)**
- Every existing affiliate URL was compared byte-for-byte between live and patched files — identical.
- All Amazon `/dp/` links retain `?tag=goodealneed04-20&linkCode=ogi&th=1&psc=1`, `target="_blank"`, and `rel="nofollow noopener sponsored"`.
- Generated/static links reuse the same direct-link format; no shorteners, redirects, or cloaked URLs.
- No ASINs, prices or ratings were invented; placeholder `B0XXXXXXX` entries exist only in unpublished templates and must be replaced before any publish.

## Deployment steps (GitHub Pages)

1. Copy `pages/*.html` over the existing files at repo root (same filenames).
2. Copy `robots.txt`, `sitemap.xml`, `favicon.svg`, `og-default.jpg`, `404.html` to repo root.
3. **Do not deploy `templates/` as live pages.** TODO placeholders would create thin public URLs. Keep templates in a non-published location (separate branch, `/src/templates` built by GitHub Actions, or delete after filling); publish a filled template only as the final `best-*.html`.
4. Push and let Pages rebuild.
5. **Settings → Pages → Enforce HTTPS: ON** (currently HTTP serves duplicate content with no redirect).
6. Post-deploy checks:
   - `curl -I https://cargadgetfinds.com/robots.txt` → 200
   - View-source on a list page: canonical, `sp-card` grid, ItemList/FAQ schema present
   - Click a buy link: address bar contains `tag=goodealneed04-20`
   - Rich Results Test on a list page → Breadcrumb, FAQ, ItemList eligible

## After deployment

Follow `visibility-launch-playbook.md`: submit the sitemap in GSC + Bing Webmaster Tools, request indexing for priority URLs, monitor the Pages report weekly, and work through the long-tail keyword plan. `content-upgrade-checklist.md` covers per-product data depth, images, E-E-A-T, and monitoring.

## Remaining manual work (code cannot do these)

- Fill template slots with real researched products, specs, pros/cons and images (checklist section 1).
- Expand thin blog posts and the backup-camera list with editorial depth.
- Add reviewer identity/test evidence (E-E-A-T) and visible "Last updated" dates.
- Build backlinks and branded presence over time (playbook section 6).
