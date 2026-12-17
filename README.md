# Walter's Picks — TikTok Shop Showcase

A clean, searchable catalog of Walter's TikTok Shop product showcase (799
products), built as a single static page. No frameworks, no build step, no
external assets — just `index.html` and `products.json`.

## Files

- `index.html` — the whole site (inline CSS + JS). It loads `products.json`
  at runtime from the same directory.
- `products.json` — the catalog data: `{ "products": [{name, pdp, category}…],
  "featured": [pdp…] }`. `featured` holds the PDPs for the "Walter's Top
  Picks" row at the top of the page, in display order.

## Deployment

1. Push this folder to the GitHub repo **`walter-border-showcase`**.
2. Import that repo in [Vercel](https://vercel.com) as a new project — no
   framework preset needed (choose "Other"), no build command, output
   directory = repo root. Every push to the repo then auto-deploys.

Note: the page must be served over HTTP(S) — opening `index.html` straight
from a file explorer can block the `products.json` fetch in some browsers.
Vercel (or any static host / local server) works fine.

## Updating the products

The catalog is generated from Randy's showcase inventory
(`goals/showcase-carousel-program-dec-5-24/hidden_files/state.json`) by the
build script at `.tmp/showcase-site/build_products.py` in the workspace:

```bash
python3 ~/workspace/.tmp/showcase-site/build_products.py
```

That rewrites `products.json` in this folder: it dedupes the inventory by
PDP, assigns each product a category with deterministic keyword rules (first
matching rule wins — see the script for the priority order), and re-emits the
featured Top Picks list (the `FEATURED` constant in the script, matched from
collection 1 of the showcase collection plan).

To change the site by hand instead, just edit `products.json` directly —
add/remove product objects or PDPs in `featured` — and push. To change
categories at scale, edit the rules in the build script and re-run it.
