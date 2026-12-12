<!-- Added by DK on 2026-12-07: Theme handover README covering custom code, app scripts and what the theme depends on -->

# Boond 2025 Theme: Custom Code, Apps and Dependencies

This document lists everything added to the Boond theme on top of the base Shopify theme. It covers:

1. **Custom code and app scripts** built into the theme (checkout, tracking, reviews and others), and whether each one is still in use.
2. **Settings, metafields and apps** the theme needs, so a copy of the theme keeps working.

Status was checked against the theme files on 7 December 2026.

<!-- Added by DK on 2026-12-12 -->
> **Installing this theme without the GitHub connection (zip upload or Shopify CLI)?** See [dk_theme-install-guide.md](dk_theme-install-guide.md).

**Status key**

| Status | Meaning |
|---|---|
| ✅ In use | Active and visible to customers |
| ⚠️ Installed, not used | Code or app is present but switched off or placed nowhere |
| 🗑️ Legacy | Left over from an old setup. Safe to remove after testing. |

---

## 1. Custom code and app scripts

### 1.1 Checkout: Shopflo (India only) ✅ In use

Shopflo is wired directly into the theme code, not added as an app embed. It is the most important dependency in this list.

**How it works**

- Visitors whose browser timezone is India (`Asia/Kolkata` / `Asia/Calcutta`) get the **Shopflo checkout**.
- Everyone else goes to the standard Shopify checkout (`/checkout`).
- To test the Shopflo checkout from outside India, add `?flo=in` to any store URL. The setting lasts for the browser session.

**Where it lives**

| File | What it does |
|---|---|
| `layout/theme.liquid` | Loads the Shopflo script and holds the `isFloIndia()` and `openCheckout()` routing logic |
| `snippets/cart-summary.liquid` | Cart **Checkout** button (`#checkout2`) calls `openCheckout()` |
| `blocks/accelerated-checkout.liquid` | Product page **BUY IT NOW** button (`#flo-buy-now-button`) calls `openCheckout()`. The default Shopify dynamic checkout button is commented out. |
| `assets/product-form.js` (line ~238) | Calls `handleFloCartBtn()` after every add to cart |
| `blocks/dk-upsell-product.liquid` | Calls `handleFloCartBtn()` after an upsell is added |
| `snippets/cart-bubble.liquid` | Adds the `flo-cart-icon-bubble` class to the cart count so Shopflo can update it |
| `templates/product.dk-attars.json` | Custom Liquid block with `<div id="shopflo-pdp-discount-widget">` (Shopflo discount widget on attar pages) |

> **⚠️ Do not remove the Shopflo scripts without also removing the code above.** The theme calls `handleFloCartBtn()` and `handleFloCheckoutBtn()`, which come from the Shopflo script. Without that script, add-to-cart throws an error and the cart drawer stops updating.

**Points to clean up**

- The Shopflo script is loaded **twice** in `theme.liquid`: once from `d24sh1msnqkirc.cloudfront.net` and once from `bridge.shopflo.com`. Confirm with Shopflo which one is current, then remove the other.
- The `MutationObserver` block in `theme.liquid` that looks for `#slidecarthq` / `#slidecart-checkout-form` is 🗑️ **legacy**. It was written for the Slide Cart app, which is no longer installed.
- `setBuyNowButton()` in `theme.liquid` refers to `#slidecart-checkout-form` and `#shopify_buy_now_button_wrapper`. Neither exists in the theme, so non-India visitors get a console error on product pages. The page still works, but this should be tidied up.

### 1.2 Geo redirect (US and Canada) ✅ In use

- **File:** `layout/theme.liquid`, at the top of `<head>`
- **What it does:** Visitors in the US or Canada are sent to **https://boondnaturals.com**. Bots and the theme editor are never redirected.
- **How:** Looks up the visitor's country with the free third-party service `api.country.is`.
- **Bypass:** `?geo=in` turns the redirect off for that browser session.
- **Settings:** Theme settings → **Geo Redirect**. The on/off switch is **on**, and the destination URL is the default `https://boondnaturals.com`.

### 1.3 Tracking and analytics

| Tool | How it is added | Status |
|---|---|---|
| **Microsoft Clarity** (`clarity_js` and `brandAgents_js`) | App embed | ✅ In use |
| **Meta pixel / Google Analytics / Google Ads / GTM** | **Not in the theme code.** These run through Shopify's own channels and are managed under *Settings → Customer events* and the Facebook & Instagram and Google & YouTube sales channels. | Store-level, not affected by a theme copy |

Apart from Clarity, the theme files contain no tracking pixels.

### 1.4 Reviews: Judge.me ✅ In use

- **App embed:** `judgeme_core`, enabled
- **App blocks placed in templates:**
  - Star badge (`preview_badge`) on the product template, all `product.dk-*` templates and the collection template
  - Home page star badge (`preview_badge_homepage`) on `index.json`
  - Full review widget (`review_widget`) on `product.json`, `dk-attars`, `dk-dhoop`, `dk-journal`, `dk-khazana` and `dk-sitara2`
- **Theme code that reads Judge.me data:** `blocks/review.liquid` and `blocks/dk_featured-products-carousel.liquid` read the standard `reviews.rating` and `reviews.rating_count` metafields, which Judge.me fills in.

### 1.5 Other apps

| App | How it is added | Where | Status |
|---|---|---|---|
| **Omnisend** (email/SMS) | App embed | Site-wide | ✅ In use |
| **Kwikpass** (GoKwik login) | App embed | Site-wide | ✅ In use |
| **Alia** | App embed | Site-wide | ✅ In use |
| **Shopify Forms** | App embed + inline block | `page.bulk-orders` | ✅ In use |
| **Quinn** (shoppable video reels) | App embed + blocks | Home page, `product.json`, `dk-attars`, `dk-khazana`, `dk-sitara` | ✅ In use |
| **Instafeed** (Instagram feed) | App blocks | Home page, `page.wedding-bulk-v2` | ✅ In use |
| **Upload-Lift** (file upload on product) | App embed + block | `product.dk-sitara` | ✅ In use |
| **Tally** (forms) | Iframes in Custom Liquid blocks, no app | `page.bulk-orders`, `corporate-gifting`, `gifting`, `special-occassions`, `visit-us`, `wedding-bulk-v2` | ✅ In use |
| **GemPages** (page builder) | `snippets/gp-head.liquid`, `layout/theme.gempages.*.liquid`, `sections/gp-variant-selected.liquid`, `assets/gp-global.css`, `*.gem-*` / `*.gp-template-*` templates | none of the main layouts render `gp-head` | 🗑️ Legacy. Check that no live page is still assigned a GemPages template before removing. |
| **Globo Product Options** | App embed (**disabled**) + one block | `product.dk-sitara2` | ⚠️ Installed, not used |
| **Optis / BSS Product Options** | App embed (**disabled**) + `templates/search.bss.po.liquid` | n/a | 🗑️ Legacy |
| **Shopify Inbox** (chat) | App embed (**disabled**) | n/a | ⚠️ Installed, not used |
| **Slide Cart** | Leftover script in `theme.liquid` only | n/a | 🗑️ Legacy (see 1.1) |

### 1.6 Other hard-coded custom code

| Item | File | Status | Notes |
|---|---|---|---|
| **WhatsApp chat button** | `layout/theme.liquid` + `assets/custom.css` (`.wa-custom-float`) | ✅ In use | Phone number **+91 73079 53240** is hard-coded. |
| `closeCartDrawer()` helper | `layout/theme.liquid` | ✅ In use | Closes the cart drawer when the Shopflo checkout opens |
| Custom stylesheet | `assets/custom.css` | ✅ In use | WhatsApp button and pre-order text styles |

### 1.7 DK custom sections and blocks

These were built for Boond. Sections and blocks that appear in no template are still available in the theme editor, so they can be added again without new code.

| Component | Type | Status | Depends on |
|---|---|---|---|
| `dk_header` | Section | ✅ In use (live site header) | Menu `2025-menu-dk` |
| `dk_press` | Section | ✅ In use | none |
| `dk_pull-quote` | Section | ✅ In use (3 templates) | none |
| `dk_reviews` | Section | ✅ In use (2 templates) | none |
| `dk_scent-quiz` | Section | ✅ In use (`page.scent-quiz`) | Collection `attars`, `assets/dk-scent-quiz.js`, `assets/dk-scent-quiz-config.json`, scent quiz metafields (see 2.2) |
| `dk_tabbed-collections` | Section | ✅ In use | Collections chosen in the editor |
| `dk-price` | Block | ✅ In use (11 templates) | none |
| `dk_text` | Block | ✅ In use (13 templates) | none |
| `dk_scent-family` | Block | ✅ In use (3 templates) | `custom.scent_family` metafield |
| `dk-upsell-product` | Block | ✅ In use (2 templates) | `custom.upsell_product_variant` metafield |
| `product-card-badges` / `product-card-gender-badge` | Snippets | ✅ In use (all product cards) | `custom.badge_type`, `custom.badge_text`, `custom.gender` |
| `dk_comparison-table` + `_dk-comparison-row` | Section + block | ⚠️ Not placed | none |
| `dk_scent-family-rows` | Section | ⚠️ Not placed | `custom.scent_family` |
| `dk_gender-badge` | Block | ⚠️ Not placed on its own (the snippet version is used in cards) | `custom.gender` |
| `dk-product-bullets`, `dk-product-bullets-with-text` | Blocks | ⚠️ Not placed. The product templates now use dynamic sources instead. | `custom.product_bullets*` |
| `dk_collection-promo-tile` | Block | ⚠️ Not placed | none |
| **DK Mega Menu** (`snippets/dk_mega-menu*.liquid`, `blocks/dk_menu-column`, `dk_nav-categories`, `dk_featured-products-carousel`) | Snippets + blocks | ⚠️ Not used. The live header is `dk_header`, which replaced the original `header` section and its mega menu. | Only applies if the old header is restored |

Setup guides for the DK features are in `setup-guides/` and `references/`.

---

## 2. What the theme needs to work

### 2.1 Apps that must stay installed

If any of these is uninstalled, part of the site will break or go blank:

1. **Shopflo**: India checkout. Also required by the add-to-cart code (see 1.1).
2. **Judge.me**: star ratings and reviews.
3. **Quinn**: video reels on the home page and product pages.
4. **Instafeed**: Instagram feed on the home page.
5. **Omnisend, Kwikpass, Alia, Microsoft Clarity**: enabled app embeds.
6. **Shopify Forms**: bulk orders page.
7. **Upload-Lift**: `dk-sitara` product page.

### 2.2 Metafields (Product)

Create these under *Settings → Custom data → Products*. All use the `custom` namespace unless noted otherwise.

**Used by theme code**

| Metafield | Type | Used for |
|---|---|---|
| `custom.gender` | Single line text | Gender badge on product cards, scent quiz |
| `custom.scent_family` | **List** of single line text, with **storefront filtering enabled** | Scent family pills (link to filtered collection), scent quiz |
| `custom.badge_type` | Single line text | Overrides the product card badge (for example `coming_soon`) |
| `custom.badge_text` | Single line text | Custom badge label |
| `custom.upsell_product_variant` | Product variant reference | "Pair it with" upsell block |
| `custom.upsell_block_bg` | Color | Upsell block background (optional) |
| `custom.occasion`, `custom.intensity` | Single line text | Scent quiz matching. The quiz reads `scent_family`, `gender`, `occasion` and `intensity`, as set in the section's *Product metafields* setting. |
| `reviews.rating`, `reviews.rating_count` | Standard (filled by Judge.me) | Star ratings |

**Connected to product templates as dynamic sources**

| Metafield | Used for |
|---|---|
| `custom.product_short_highlight` | Short highlight under the title |
| `custom.product_bullets`, `custom.product_bullets_2`, `custom.product_bullets_3`, **`custom.product_bullet_4`**, `custom.product_bullets_5` | Key benefit bullets. Bullet 4's key is `product_bullet_4`, without the "s". Keep this exact key or bullet 4 disappears. |
| `custom.how_to_use` | "How to use" tab |
| `custom.how_it_s_made` | "How it's made" tab |
| `custom.inside_the_box` | "Inside the box" tab |
| `custom.ingredients` | Ingredients |
| `custom.ideal_for` | Ideal for |
| `custom.product_video` | Product video |

**Shop metafields:** `GEMPAGES.*` are used only by the legacy GemPages code and are not needed.

### 2.3 Theme settings to check after copying

| Setting | Location | Current value |
|---|---|---|
| Geo redirect on/off | Theme settings → Geo Redirect | **On** |
| Geo redirect URL | Theme settings → Geo Redirect | `https://boondnaturals.com` |
| Product card image cycling | Theme settings → Animations | Theme default |
| Badge colours, sale badge type (percent) | Theme settings → Badges | Custom values |
| Header menu | Header → DK Header section | `2025-menu-dk` |

### 2.4 Navigation, collections and templates

- **Menu `2025-menu-dk`** must exist (used by the header).
- **Collection handle `attars`** must exist (scent quiz and scent family pill links).
- **Alternate product templates** are assigned to individual products in the admin: `dk-attars`, `dk-dhoop`, `dk-gulab-jal`, `dk-journal`, `dk-khazana`, `dk-sitara`, `dk-sitara2`. **Keep these file names the same** in any copy. A product whose template is missing falls back to the default product template.
- **Alternate page templates** (`page.scent-quiz`, `page.bulk-orders`, `page.gifting` and others) are assigned per page in the same way.

---

## 3. Checklist for copying the theme

### Duplicating within the same store

When you duplicate the theme from *Online Store → Themes*, all code, app blocks and app embed settings are copied. Metafields, menus, collections and pixels belong to the store, so they are not affected.

- [ ] Preview the copy from an India timezone, or with `?flo=in`, and check that **Checkout** and **BUY IT NOW** open Shopflo.
- [ ] Preview with `?geo=in` from outside India so the geo redirect doesn't send you away.
- [ ] Check that Judge.me stars, Quinn reels and the Instafeed show on the home page and product pages.
- [ ] Open *Customize → App embeds* and confirm Clarity, Judge.me, Omnisend, Kwikpass, Alia, Quinn, Upload-Lift and Forms are switched on.
- [ ] Add a product to the cart and check that the cart drawer updates and the browser console shows no errors.

### Copying to a different store

Also:

- [ ] Install every app in section 2.1. App blocks for apps that aren't installed are dropped silently.
- [ ] Create every metafield definition in section 2.2 with the **same namespace, key and type**, and turn on storefront filtering for `custom.scent_family`.
- [ ] Create the `2025-menu-dk` menu and the `attars` collection.
- [ ] Set up Shopflo for the new store. The script in `theme.liquid` is not tied to a store, but Shopflo has to be configured on their side.
- [ ] Update the WhatsApp number in `layout/theme.liquid` if it changes.
- [ ] Set up pixels (Meta, Google) again under *Settings → Customer events*, because they are not part of the theme.
