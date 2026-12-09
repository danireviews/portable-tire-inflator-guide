# BarGauge — Cordless Portable Tire Inflator Guide (2027)

Static, zero-iframe 2027 hardware review site and interactive fit matcher for cordless portable tire inflators, published via GitHub Pages at `https://danireviews.github.io/portable-tire-inflator-guide/`.

## Verified 2027 Models Covered

- **Milwaukee M18 Inflator (2848-20)** — 150 PSI max, Milwaukee M18 18V platform (tool-only), 7.0 lbs bare, TrueFill auto-check accuracy and 4 PSI memory presets.
- **DeWalt DCC020IB** — 160 PSI max, triple power source (20V MAX battery + 12V DC car cord + optional 110V AC), 5.5 lbs bare, dual high-pressure and high-volume hoses.
- **Fanttik X8 Apex** — 150 PSI max, 28.86 Wh built-in USB-C battery (doubles as power bank), 1.3 lbs (590 g), auto-shutoff digital gauge for gloveboxes and motorcycles.
- **AstroAI 20V Cordless Inflator** — 160 PSI max, includes removable 20V 2.0Ah (~40 Wh) battery and 12V DC car backup cord, ~4.1 lbs drill-style grip, digital auto-shutoff.

## Architecture

- **Zero iframes**: All four pages (`index.html`, `compare.html`, `buying-guide.html`, `disclosure.html`) are pre-rendered as pure semantic HTML with structured JSON-LD (`WebSite`, `Article`, `ItemList`, `FAQPage`, `BreadcrumbList`), `robots.txt`, and `sitemap.xml`.
- **Native DOM progressive enhancement**: The interactive carry-weight, PSI, 12V backup, and USB-C matcher hydrates directly over pre-rendered markup using `src/assets/matcher-core.mjs` and `src/assets/site.js`.
- **Dynamic affiliate tag injection**: No affiliate identifiers are hardcoded in source files. GitHub Actions reads the repository variable `AMAZON_AFFILIATE_TAG` at build time and writes `dist/runtime-config.js` alongside outbound Amazon search links.

## Local Development

```bash
npm test
npm run build
```

To build locally with a custom affiliate identifier or base URL:

```bash
AMAZON_AFFILIATE_TAG=example-20 SITE_URL=https://danireviews.github.io/portable-tire-inflator-guide npm run build
```
