# eswb-site

Marketing site for **Emotional Support Water Bottle**, a water reminder app for iPhone, iPad and Android by Very Important Company Inc.
Live at https://eswb.veryimportant.company

Plain HTML and one stylesheet (`assets/site.css`). No build step, no dependencies, no JavaScript.

## Source of truth for content

Copy, colours and prices come from the app repo (`~/Documents/Apps/ESWB`), not from this site:

- `原型/ESWB-Brand-Bible.html` — voice, guardrails, visual tokens, verified feature list.
- `ESWB/PLAY_STORE_PREP.md` — the 7-tier Tip Jar table with USD prices.
- `ESWB/APP_REVIEW.md` — positioning and the free-vs-tip explainer (§8).

Rules that matter here: full product name in public copy, "Log a Sip" capitalized, no health-outcome claims, no invented features, Night text on the cyan fill (never white on cyan).

## Layout

- `index.html` is the home page. `pricing/`, `water-reminder-app/` and `changelog/` are one folder per page, each with an `index.html` inside.
- `assets/` holds the stylesheet and icons. `images/` holds the App Store screenshots and the share image.
- `robots.txt`, `sitemap.xml` and `llms.txt` are for search engines and AI crawlers. Add new pages to the sitemap.
- `CNAME` tells GitHub Pages which domain to serve. `.nojekyll` stops Pages from running Jekyll.
- `404.html` is the not-found page. It uses root-relative paths because it can be served from any URL depth.

## Editing

Each page is a complete HTML file. The header and footer are copied between pages, so change them in every file.

Structured data (JSON-LD) lives in the `<head>` of `index.html`. Keep the FAQ answers identical to the visible text.

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000/

## Deploy

GitHub Pages serves `main` (repo `Very-Important-Company/eswb-site`). Merging a PR publishes.

DNS: a CNAME record for `eswb` pointing to `very-important-company.github.io`.
