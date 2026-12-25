# boundry.company

Corporate website for Boundry. Static HTML/CSS, zero npm dependencies, built by one Node script on the
Boundry design foundation ([rkendel1/stack-ui](https://github.com/rkendel1/stack-ui)), vendored in
`vendor/stack-ui/` as a checksummed static release.

## Build and preview

```bash
node src/build.mjs                 # writes ./dist (fails if vendor/stack-ui does not match SHA256SUMS)
node src/check.mjs                 # shared header/footer, theme control, product links, no broken internal links or #fragments
node vendor/stack-ui/conformance.mjs --company --html dist --css src/styles.css   # design-foundation conformance
python3 -m http.server 8000 -d dist
```

Requires Node 18+.

## Deploying (Vercel)

`vercel.json` holds the whole deployment config: no framework, no install step, build `node src/build.mjs` followed by the site check and design-foundation conformance (a non-conforming build does not deploy), output `dist`. Import `rkendel1/boundry` in Vercel and leave the project settings at their defaults; `vercel.json` overrides them.

The config also:
- redirects `/about` → `/about/` (`trailingSlash: true`), matching the canonical URLs and sitemap;
- serves `404.html` for unknown paths;
- sets `nosniff`, `Referrer-Policy`, `X-Frame-Options: DENY` and `Permissions-Policy` headers;
- caches `styles.css` for a year (pages reference it with a content-hash query, so changes bust the cache).

`www.boundry.company` is the canonical host (`content/site.json → origin`): production redirects `boundry.company` to it, so canonical URLs and the sitemap must name it too. To make the bare domain canonical instead, change the redirect under Project → Settings → Domains and `origin` together.

## Where things live

| What | File |
|---|---|
| Product directory (name, description, URL, status, npm packages) | `content/products.json` |
| Product accents, the Boundry mark, the shared portfolio, header, footer, tokens | `vendor/stack-ui/` (upgrade by replacing the directory with a newer release) |
| Company settings, contact email, inquiry types, architecture layout | `content/site.json` |
| Page templates and copy | `src/build.mjs` |
| Stack map (`/stack/`): components, layers, composition, boundaries, evidence | `content/stack.json`, rendered by `src/stack.mjs` |
| Site styles (local names mapped to foundation tokens at the top) | `src/styles.css` |
| Vercel deployment config | `vercel.json` |
| Extra static files copied verbatim (e.g. og images) | `static/` |
| Ecosystem Intelligence: event contract, ingestion, owner query API (`/api/intelligence/v1/`) | `intelligence/` (see its README), function adapter `api/intelligence.mjs` |
| Ecosystem Intelligence architecture and ownership audit (Phase 0): decisions, evidence, unresolved questions, implementation sequence; the minimum event contract | `docs/architecture/ecosystem-intelligence.md`, `docs/architecture/ecosystem-events.md` |

## Adding a product

1. Add the product to the design foundation first (accent in `brand.json`, entry in `brand.js`; see stack-ui `docs/release.md`) and vendor that release.
1. Add its logo as `static/images/products/<id>.png` (square, from the product's own repository).
1. Add an entry to `content/products.json` (`id`, `name`, `category`, `summary`, `responsibility` required; `url` may be `null`). The build fails if it is not in the shared portfolio or its name differs. List its published npm packages in `packages` (`{ name, purpose }`) and the card's command in `install`; the build checks the names, and `src/check.mjs` checks each is linked on Ecosystem.
2. Optionally place its `id` in `site.json → architecture.rows` (or as `side`).
3. Run the build. The product appears on Home, Ecosystem, Architecture, Investors, Contact and the footer.

The build fails on missing fields, duplicate ids, non-https URLs, unknown statuses, or architecture references to unknown products. It prints notes for products with no status or no diagram placement.

## Stack map

`/stack/` is organized as three maps: the **product map** (a page per component, plus the agent and evidence layer), the **composition map** (lifecycle, worked example, composition matrix, boundaries) and the **evidence map** (known implementation position). Components that are Boundry products take their name, site, npm packages and status from `content/products.json`; Resolver, Intent, AppPort Services and Chip / FX / PAX are described only in `content/stack.json`, because they are not in the shared portfolio. Every id referenced in `stack.json` must resolve or the build fails. Resolver (`@appport/resolver`), Chip (`@appport/chip`) and FX (`@appport/fx`) list their npm packages in `stack.json`, and `src/check.mjs` checks each is linked from its stack page; PAX links to its source, `rkendel1/pax`, which ships a native `pax` executable. Chip began as Vercel's Apache-2.0 `eve` framework and is decoupled from Vercel (Vercel remains one target); the site keeps a short attribution line. Update `asOf` and each `position` when the implementation position changes; a position is not a claim of operational verification.

## Product pages, guides and machine-readable catalog

`content/discovery/` is generated in `rkendel1/disco` and copied here with `npm run export` in that repository. It holds the pages under `/products/` and `/guides/`, `catalog.json`, `llms.txt` and the Markdown version of each page. Do not edit it here. Every statement in it cites evidence that disco checks. When a product's name, summary or status changes in `content/products.json`, `src/check.mjs` fails until the pages are regenerated.

## Before launch — needs confirmation

- **Contact email.** `hello@boundry.company` is a placeholder in `site.json`; every mailto link uses it.
- **Development status.** Set to match the investor deck: FeltKit, FeltDB and AppPort `preview` (working beta), AppBoundry and AuthBoundry `in-development` (early). Every product now has packages on npm (`packages` in `content/products.json`, checked against registry.npmjs.org on 2026-11-03); whether that moves AppBoundry or AuthBoundry to `preview` is the owner's call. Change them in `content/products.json` as products move.
- **Founder portrait.** None is published. To add one, put the supplied photo in `static/images/` and set `founder.portrait` in `site.json` (e.g. `"/images/randy-kendel.jpg"`, ideally 4:5). The build fails if the file is missing. Do not substitute a generated image.
- **AppPort** will not have a website (owner, 2026-11-03; `url: null`). Its card shows "No separate website" and links to its Ecosystem entry and its npm packages.
- **Logo master file.** The mark in `vendor/stack-ui/brand/` is a vector redraw of the supplied logo; commit the master artwork to stack-ui to replace it.
- **Theme preference key changed** from `theme` to `stack-ui.theme` (shared by every Boundry site). A visitor's earlier manual choice is not carried over; the default is still the system theme.

## Ecosystem Intelligence

`intelligence/` is Boundry's own backend for ecosystem intelligence: products report structured events, they are stored
with provenance in FeltDB, and the owner queries them privately. It runs as one Vercel Function in this project; the site
build above does not use it and stays dependency-free (the function's dependencies are installed into
`intelligence/node_modules` only). See [`intelligence/README.md`](intelligence/README.md).
