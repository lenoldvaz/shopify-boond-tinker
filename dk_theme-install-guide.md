<!-- Added by DK on 2026-12-12: How to install and work on this theme without the Shopify GitHub connection -->

# Installing and Working on the Boond Theme (Without the GitHub Connection)

This guide is for developers who want to put this theme on a Shopify store, or work on it, **without** using Shopify's GitHub integration.

There are two ways:

| | Option A: Upload a .zip | Option B: Shopify CLI |
|---|---|---|
| Best for | A one-off copy of the theme | Ongoing development |
| Tools needed | None, only a browser | Node.js + Shopify CLI |
| Live preview while editing | No | Yes (`shopify theme dev`) |

Before going live with either option, read [README.md](README.md). It lists the apps, metafields and settings the theme needs.

---

## Why the GitHub "Download ZIP" upload failed before

Uploading the zip downloaded from GitHub gave the error **"file contains Liquid templates that can't be parsed"**. Shopify's theme editor accepts some loosely written Liquid that the **.zip upload rejects**. Three files had this problem:

| File | Problem |
|---|---|
| `blocks/dk-product-bullets.liquid` | Filters inside square brackets, e.g. `block.settings["bullet_text_" \| append: i]` |
| `sections/main-collection.liquid` | `{% content_for 'block' %}` given variables. It only accepts fixed text. |
| `blocks/dk-product-bullets-with-text.liquid` | Liquid variables inside `{% stylesheet %}`, which only allows plain CSS |

**These were fixed on 12 December 2026.** Download a fresh copy from GitHub. A zip downloaded before that date will still fail.

---

## Option A: Upload a .zip

### 1. Get the code

On GitHub, click **Code → Download ZIP** and unzip it.

### 2. Make a clean zip

The GitHub download wraps everything in a `shopify-boond-tinker-main/` folder and includes files that aren't part of the theme, such as `README.md`, `CLAUDE.md` and `references/`. Shopify wants **only the theme folders, at the top level of the zip**.

On a Mac or in Linux, open Terminal in the unzipped folder and run:

```sh
zip -r boond-theme.zip assets blocks config layout locales sections snippets templates -x "*.DS_Store"
```

On Windows, open the unzipped folder and select these 8 folders:

```
assets  blocks  config  layout  locales  sections  snippets  templates
```

Right-click → **Send to → Compressed (zipped) folder**.

When you open the zip, these 8 folders must be at the top level, **not** inside another folder.

### 3. Upload

1. Shopify admin → **Online Store → Themes**
2. Scroll to **Theme library** → **Add theme → Upload zip file**
3. Choose `boond-theme.zip`. The maximum size is 50 MB; this theme is about 1.2 MB.

The theme arrives **unpublished**. It includes all theme settings, app embed on/off states and page layouts, because these are stored in `config/settings_data.json` and `templates/*.json`.

### 4. Check before publishing

Work through the checklist in [README.md, section 3](README.md#3-checklist-for-copying-the-theme). The key checks:

- Preview the copy. Add `?geo=in` to the URL so the US/Canada redirect doesn't send you away.
- Add `?flo=in` and check that **Checkout** and **BUY IT NOW** open Shopflo.
- Add something to the cart and check the browser console shows no errors.
- Open **Customize → App embeds** and check the apps are switched on.

---

## Option B: Shopify CLI (recommended for development)

### 1. Install

You need [Node.js](https://nodejs.org) 18 or newer. Then install the CLI:

```sh
npm install -g @shopify/cli@latest
shopify version
```

You also need a staff or collaborator account on the store with the **Themes** permission.

### 2. Get the code

```sh
git clone https://github.com/lenoldvaz/shopify-boond-tinker.git
cd shopify-boond-tinker
```

If you don't have access to the repo, use the zip from Option A, step 1.

### 3. Pull the latest version from the store

The live theme may have changes made in the theme editor that aren't in this code. Pull them first:

```sh
shopify theme list --store your-store.myshopify.com
shopify theme pull --store your-store.myshopify.com --theme <THEME_ID>
```

### 4. Preview locally

```sh
shopify theme dev --store your-store.myshopify.com
```

This prints a preview URL that reloads as you save files. Nothing is published.

### 5. Check for errors

```sh
shopify theme check --fail-level error
```

Look for **`LiquidSyntaxError`** and **`StaticStylesheetAndJavascriptTags`**. These are the errors that block a zip upload.

You can ignore:

- `JSONMissingBlock` for `shopify://apps/...` blocks (these are app blocks that live in the store)
- `MatchingTranslations`

### 6. Push

To push as a **new, unpublished** theme, which is safe:

```sh
shopify theme push --store your-store.myshopify.com --unpublished
```

To update an existing theme:

```sh
shopify theme push --store your-store.myshopify.com --theme <THEME_ID>
```

> **⚠️ Pushing to the live theme overwrites what is there**, including changes the team made in the theme editor (`config/settings_data.json` and `templates/*.json`). Always `pull` first (step 3), or push to an unpublished copy and publish it from the admin.

---

## Keeping copies in sync

- **The GitHub repo is connected to the live theme**, and changes sync both ways. A theme uploaded by zip or pushed by CLI is **not** connected. Changes made to it don't go back to GitHub, and later GitHub changes don't reach it.
- If you work on a separate copy, agree on one source of truth before you start, so the two versions don't drift apart.
- The `references/` and `setup-guides/` folders and the `.md` files are documentation only. Shopify ignores them, and they never need to be uploaded.

---

## Troubleshooting

| Error or problem | Cause | Fix |
|---|---|---|
| "file contains Liquid templates that can't be parsed" | A .liquid file uses syntax only the theme editor allows | Run `shopify theme check --fail-level error` and fix every `LiquidSyntaxError` / `StaticStylesheetAndJavascriptTags` |
| "zip does not contain a valid theme" / "missing layout/theme.liquid" | Theme folders are inside another folder in the zip | Re-zip as in Option A, step 2 |
| Reviews, reels or Instagram feed missing on the copy | App not installed on this store | Install the app (see [README.md, section 2.1](README.md#21-apps-that-must-stay-installed)) |
| Product pages lose bullets or tabs | Metafield definitions missing or keys renamed | Create them exactly as in [README.md, section 2.2](README.md#22-metafields-product) |
| Add to cart does nothing / console shows `handleFloCartBtn is not defined` | Shopflo script blocked or removed | Keep the Shopflo scripts in `layout/theme.liquid` (see [README.md, section 1.1](README.md#11-checkout-shopflo-india-only--in-use)) |
| Preview redirects to boondnaturals.com | Geo redirect for US/Canada visitors | Add `?geo=in` to the preview URL |
