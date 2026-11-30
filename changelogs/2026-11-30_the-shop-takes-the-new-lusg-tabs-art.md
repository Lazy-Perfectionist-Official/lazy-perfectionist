---
title: 2026-11-30 - The shop takes the new LUSG Tabs art
description: The LUSG Tabs image was replaced on Ko-fi and synced into the site — new content-addressed art for the first shelf row — and the shop sync now opens each product in its own browser context, because Ko-fi's bot check stays on a context once it fires.
commit: pending
author: Samuel Lee
date: 2026-11-30
category: 🛍️ Store
impact: The shop art on the cover, /shop and both search screens; the shop's tags
---

# 📅 2026-11-30 - The Shop Takes the New LUSG Tabs Art

**Author**: Samuel Lee
**Category**: 🛍️ Store
**Impact**: The shop art on the cover, /shop and both search screens; the shop's tags

## 🎯 Overview

The LUSG Tabs product carries new art on Ko-fi. The site does not read
Ko-fi at runtime — the shop is synced once per change (`npm run
sync:shop`) into `src/lib/kofi-shop.json` and content-addressed files
under `public/assets/img/kofi-shop/` — so the new image reaches the
site only after a sync and a commit.

The sync had also stopped working: Ko-fi's bot check now holds a
browser context after the first product, so every later product page
in the same context answered with the "Just a moment…" interstitial
and the script failed with `no product data on …`. Each product is now
read in its own context.

## 📐 What changed

- **The new LUSG Tabs art is in the shelf**: `kofi-99845cdc4d.jpg`
  (480×480, the same dimensions as the file it replaces), and the old
  `kofi-fa469a00d5.jpg` is gone — the sync deletes art the listing no
  longer uses. The other four products keep their files, because the
  hash is the bytes.
- **`scripts/sync-kofi-shop.mjs` opens a fresh context per product.**
  The listing page still owns its own context for the product URLs and
  the category read; each product page gets a new one and closes it
  after reading.
- **The tag shelf now reads "Jam track"**, not "Jam tracks". Ko-fi's
  category API (`/api/shop/…/categories/public` and the shop items
  list) answers the bot check with 403, so the sync falls back to the
  tags it derives from the product name — the path the script has
  always documented. The author's "Jam tracks" category returns to the
  data as soon as that API is readable again; the dedupe rule keeps
  the author's wording over the derived one.

## ✅ Verification

- The sync printed five products with one changed image and wrote
  `src/lib/kofi-shop.json`; the art was opened and compared with the
  file from `origin/main` — it is the new piece, not a re-encoding of
  the old one.
- Full suite against a production build: **221 passed, 7 skipped, 0
  failed**.

## 📝 Notes

- Nothing outside the two image files and the listing JSON reaches the
  page: `src/lib/shop.ts` still merges the curated summaries over the
  synced listing, and the curated keys match the five slugs.
- The categories 403 is a Ko-fi/Cloudflare condition, not a script
  regression; the warning the sync prints when the read fails is the
  tell.
