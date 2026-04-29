<div align="center">

# Pro Church Lights — Shopify Theme Portfolio

### Custom theme work for [prochurchlights.com](https://prochurchlights.com): WordPress → Shopify migration, deep buy-flow customisation, variant-level inventory logic, and a serverless tax-exempt order pipeline.

[![Live Site](https://img.shields.io/badge/Live%20Site-prochurchlights.com-2EA44F?style=for-the-badge)](https://prochurchlights.com)

[![Shopify](https://img.shields.io/badge/Shopify-Online%20Store%202.0-7AB55C?logo=shopify&logoColor=white)](#)
[![Liquid](https://img.shields.io/badge/Liquid-Templating-002E25)](#)
[![Vanilla JS](https://img.shields.io/badge/Vanilla%20JS-No%20framework-F7DF1E?logo=javascript&logoColor=black)](#)
[![Apps Script](https://img.shields.io/badge/Apps%20Script-Serverless%20glue-4285F4?logo=google&logoColor=white)](#)
[![Cloudflare](https://img.shields.io/badge/Cloudflare%20DNS-F38020?logo=cloudflare&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Status-Live%20%26%20ongoing-success)](#)

</div>

---

> **Case study.** Public writeup of the engineering work delivered to Pro Church Lights. The full theme source belongs to the client and to the underlying commercial base theme and is not published here.

**Client:** [Pro Church Lights](https://prochurchlights.com) — stage and worship lighting fixtures and design services for churches
**Role:** Sole developer · ongoing engagement
**Scope:** Full WordPress → Shopify migration, custom theme development, SEO recovery, serverless integrations

<div align="center">

<img src="docs/01-homepage.png" alt="Pro Church Lights — homepage" width="900" />

<sub><i>Homepage of the live store at <a href="https://prochurchlights.com">prochurchlights.com</a></i></sub>

</div>

---

## What was built

Pro Church Lights migrated their entire site from a WordPress installation to a Shopify storefront and needed deep customisation beyond what their commercial base theme offered. The engagement spans:

- Full **DNS cutover** from WordPress to Shopify (Cloudflare-managed)
- **SEO recovery** for 80+ broken legacy URLs (custom redirect map, audited via the Wayback Machine CDX API)
- Custom **buy-flow logic** — skip-cart direct checkout for service products
- **Variant-level inventory and out-of-stock messaging** (Shopify natively only supports product-level OOS)
- **Required-choice modal flow** for products with mandatory accessory selection
- Custom **optional-accessory modal** with cart-section live updates
- **Newsletter popup fix** — confirmation visibility after page reload
- **Serverless tax-exempt order pipeline** (replaced a paid Shopify app)
- **Tax-exempt certificate upload flow** via Google Form + Drive integration
- Pricing rolled across multiple page templates

All customisations follow a strict scope-isolation principle: **each change is gated to a single file or a single block** so it cannot regress unrelated parts of the site.

---

## The shop and a service page

<div align="center">

<img src="docs/02-shop.png" alt="Shop — collection page with filters" width="900" />

<sub><i>Collection page — 149 products with availability / type / colour / price filters and the universal navigation chrome.</i></sub>

</div>

<div align="center">

<img src="docs/04-visualize.png" alt="Visualize service page" width="900" />

<sub><i>The Visualize™ service page. Skip-cart direct-checkout buy button; price updated from $149 → $199 across three page templates.</i></sub>

</div>

---

## Tech stack

| Layer | Tools |
|-------|-------|
| **Storefront** | Shopify Online Store 2.0 · Liquid templating |
| **Theme base** | Commercial base theme (heavily customised) |
| **Frontend** | Vanilla JavaScript (no framework added), HTML, CSS |
| **Data layer** | Shopify Metafields (variant- and product-level), Shopify Sections API |
| **Integrations** | Shopify Webhooks (order events), Google Apps Script, Google Sheets, Google Forms / Drive |
| **DNS / CDN** | Cloudflare |
| **Tooling** | Shopify CLI (single-file `--only` push pattern) |

---

## Key engineering decisions

### 1. Safe-push workflow

A previous full `shopify theme push` once wiped the client's in-admin edits — recoverable from backups but a costly incident. The team adopted a **single-file push pattern** that's been the standing rule ever since:

```bash
shopify theme push --live --only <file> --nodelete --allow-live
```

Every change is *pulled fresh, diffed, edited, then pushed* with `--only` scoped to one file. No full pushes against the live theme. The pattern eliminates the entire class of bug that caused the original incident.

### 2. Variant-first, product-fallback metafield resolution

Shopify natively supports product-level out-of-stock messaging. Per-variant OOS messaging required a custom resolution chain:

```liquid
{%- assign note = variant.metafields.custom.out_of_stock_note -%}
{%- if note == blank -%}
  {%- assign note = product.metafields.custom.out_of_stock_note -%}
{%- endif -%}
```

Existing product-level setups keep working untouched. Any variant can override with its own message. **No data migration, no flag day** — new behaviour layered cleanly on top of the old.

### 3. Split suppression — server-side vs client-side

The OOS notice, inventory bar, and delivery-info blocks all needed to suppress under different conditions:

- **Service products** (`requires_shipping == false`) — server-side `unless`. Block is never rendered at all.
- **Variant out-of-stock with note set** — rendered with inline `display:none` so JS can toggle it on variant change without a page reload.

This separation prevents flicker on variant switching while still keeping the DOM clean for products that should never show these blocks.

### 4. JSON data block over per-change AJAX

Rather than fetching variant data on every variant change, each product page renders a small JSON map of *all* variants' OOS state inline:

```json
{
  "<variant_id>": {
    "managed": true,
    "qty": 0,
    "note": "Backordered until June",
    "ship_date": "2026-06-15"
  }
}
```

JS reads this on variant change. **Zero API calls, instant UI.**

> *Gotcha solved.* Liquid's `| json` filter throws on metafield objects directly. Fix: use the `.value` accessor, which returns the raw string and serialises correctly.

### 5. Shopify Cart Sections API for live updates

The custom accessory modal adds items to cart via `fetch` to `/cart/add.js`, then re-renders the cart-badge, cart-drawer, and lighting-package sections in **one round-trip**:

```
POST /cart/add.js?sections=cart-badge,cart-drawer,lighting-package
```

Returned section HTML is swapped into the DOM via the theme's `cart-component.renderCart()` method. A window-level `cart:added` event is dispatched and the cart drawer opened with `showModal()`. **No full reload, no flash of stale content.**

### 6. sessionStorage for cross-reload state

The newsletter popup's *"thanks for signing up"* confirmation originally vanished after submit because the page reloaded with `?customer_posted=true` and lost the popup state. Fix:

1. On submit, stamp `sessionStorage('pcl-newsletter-popup-submitted', '1')`
2. On next page load, if the URL flag is present **and** the storage stamp matches, re-open the dialog with the confirmation visible
3. Stamp cleared on read so it never replays

Also distinguishes the popup form's submission from a footer / inline submission of the same Shopify customer endpoint — only the popup re-opens.

### 7. No-infrastructure tax-exempt logger

Replaced a paid Shopify tax-exempt app with:

- One **Google Sheet** (manual review queue)
- One **Apps Script web app** (~50 lines, free tier)
- One **Shopify webhook** (Order creation event)

The script appends a row per order, highlights tax-exempt claims yellow, and the team filters / refunds manually. **Runtime cost: $0.** No server, no plugin, no maintenance.

---

## Selected features built

### DNS migration (WordPress → Shopify)

Cloudflare zone managed. Replaced WordPress origin records with Shopify's apex / CNAME setup. The legacy `checkout.prochurchlights.com` subdomain (WP-era) was deprecated; canonical checkout now lives on `prochurchlights.com` directly.

### URL redirect map (SEO recovery)

**80+ legacy WordPress URLs** — blog posts, product slugs, course pages, campaign landing pages — audited via the Wayback Machine CDX API and mapped to their nearest Shopify equivalent:

| Legacy URL | New URL |
|-----------|---------|
| `/pricing` | `/collections/all` |
| `/catalog` | `/pages/catalog` |
| `/lighting-for-livestream` | `/pages/live-stream-lighting` |
| `/haze-for-church-worship-services` | `/blogs/resources/should-your-church...` |

Imported via *Shopify Admin → Online Store → Navigation → URL Redirects.* Shopify only fires redirects when the URL would otherwise 404, so live URLs are never overridden.

### Skip-cart direct-checkout (Visualize service)

The Visualize™ service is a one-off purchase, not a cart item — customers should land directly on checkout. Updated buy-button URLs across three page templates:

- `templates/page.visualize.json`
- `templates/page.visual-mockup.json`
- `templates/page.pcl-visualize.json`

```diff
- https://checkout.prochurchlights.com/cart/<PRODUCT_ID>:1
+ https://prochurchlights.com/cart/<VARIANT_ID>:1
```

**Two bugs in one fix:** the legacy checkout subdomain was no longer routed post-migration, *and* the original URLs were using product IDs where Shopify expects variant IDs.

### Per-variant OOS notice with smart suppression

Files:
- `snippets/product-block-buy-buttons.liquid`
- `snippets/product-block-inventory-bar.liquid`
- `snippets/product-block-delivery-info.liquid`

Every product page renders a JSON map of all variants' OOS state. JS hooks variant-change events and toggles three blocks coherently:

- **OOS notice** — shows the variant's note + ship date
- **Inventory bar** — hides when an OOS notice is showing
- **Delivery info** — hides when an OOS notice is showing

So customers never see *"we have 5 in stock"* alongside *"out of stock — ships June 15."* Service products skip these blocks entirely server-side via `unless`.

### Required-choice modal — radio-driven mandatory accessories

For products where the customer **must** choose between options before adding to cart (e.g. *Pro Spot* lens type — four lens products that work with the fixture but only one can be selected), a required-choice radio section sits above the optional checkbox list.

Driven by a **variant** metafield (`custom.required_choice`) so different variants of the same product can require different choices. Cart-add disabled until a radio is selected. JS pulls the selected radio's product handle and includes it in the `items[]` array of the `/cart/add.js` POST.

### Optional-accessory modal — checkbox-driven add-ons

A custom modal that appears when adding certain products to cart, offering compatible accessories with checkboxes. Selected items added in the same request via `/cart/add.js` with multiple items + Sections API for live cart-drawer update.

> *Bug solved.* Original implementation used a single-product metafield, which silently failed to render the modal for any product. Fix: recreate the metafield as **List of products** type. No code bug — schema mismatch.

### Tax-exempt order logger (Apps Script + Sheets)

Stack: **Shopify Webhook → Apps Script web app → Google Sheet**

The `doPost` handler (~50 lines):

1. Receives the order-creation webhook from Shopify
2. Parses order JSON (customer, billing, totals, tax, note, tags)
3. Detects tax-exempt claims (`tax_exempt` flag, $0 tax, `"tax"` in note / tags)
4. Appends a row to the *Orders* sheet with key fields + a Status column
5. Highlights tax-exempt claims yellow for fast scanning

Replaces a paid Shopify tax-exempt app. **Total runtime cost: $0.**

---

## Documentation deliverables

Client-facing operational guides written so the team can self-serve:

- **`PCL-redirects.csv`** — final redirect map (84 entries) imported into Shopify
- **`PCL-redirects-priority.csv`** — 14-row high-priority subset for first-pass migration
- **`PCL-accessory-modal-guide.md`** — how to set up accessories on a product (List-of-products metafield)
- **`PCL-variant-oos-guide.md`** — how to set per-variant OOS notes and ship dates, including the variant-first / product-fallback behaviour, common gotchas, and bulk-edit options
- **`cloudflare-dns-steps.txt`** — step-by-step DNS migration procedure

---

## Solutions content

<div align="center">

<img src="docs/05-solutions.png" alt="Live-stream lighting solutions page" width="900" />

<sub><i>One of several solutions pages — content + media production worked through the same theme system.</i></sub>

</div>

---

## Bugs debugged along the way

A few of the more illustrative ones:

- **Buy buttons "stuck" on Visualize.** Traced to two things at once: the legacy checkout subdomain no longer routing post-migration, *and* product IDs being passed where Shopify expects variant IDs. Both fixed in the JSON templates.
- **Liquid `| json` throwing on metafields.** Resolved by the `.value` accessor, which returns the raw string suitable for JSON serialisation.
- **Accessory modal never rendering.** Root cause was the metafield was *Single Product* type, not *List of products*. No code bug — schema mismatch. Recreated as List type, all working.
- **CDN cache masking fixes.** Repeatedly verified "fix didn't work" only to discover Cloudflare was serving stale HTML. Resolution: always verify with truly unique cache-busters (`?v=$(uuidgen)`), never round numbers like `?v=1`.
- **Shopify rate limit (429s).** A parallel `curl` audit of all 80+ redirect URLs hit Shopify's rate ceiling. Switched to serial with `sleep` — completed cleanly.
- **CSV CRLF false positive.** A duplicate-detection script flagged `/collections/all` as different from `/collections/all\r` — Windows line endings. Stripped with `tr -d '\r'`.

---

## Working principles

- **Tight scope per change.** Every push is a single file via `--only <file>`. No batch pushes. The past incident permanently retired that pattern.
- **Pull → diff → edit → push.** Always pull fresh first so the edit base matches whatever the client edited in admin since last sync.
- **Layer new behaviour on top of legacy.** The variant-first OOS pattern keeps every existing product-level setup working untouched; new variant-level settings simply override per variant. Zero migration required.
- **Server-side suppression beats CSS hide when the block should never appear.** CSS hide is for state-dependent toggling (variant change); server-side `unless` is for permanent skips (service products).
- **Don't add infrastructure if a serverless glue script will do.** The tax-exempt logger is one Apps Script + one webhook — no plugin, no server, no recurring cost, no maintenance.
- **All client-facing flows tested with real CDN cache-busted requests, not just dev preview.** The CDN catches everything you don't explicitly bust.

---

## Live store

**[Visit the live store at prochurchlights.com](https://prochurchlights.com)**

---

<div align="center">

**Shan Naqvi** · automation engineer
[shannaqvi.com](https://shannaqvi.com) · [@shannaqviworld](https://github.com/shannaqviworld)

</div>
