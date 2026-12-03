# 10 — /listings cards load a 600×400 thumbnail, not the full MLS photograph

**Ask in one line:** apply `patches/6113d2e-listing-card-thumbnails.patch`, run one script, rebuild.

The patch is a `git format-patch` of commit `6113d2eb` from `offgrid1az/happyjack-site`
(branch `listings-on-latest-backup`). It was checked with `git apply --check` against the exact
code the live site is built from (`ac6fa205`), and it applies clean. Three files, no binaries.

---

## Why

Every card on `/listings` shows the **full-size** MLS photograph, hotlinked from
`cdn.photos.sparkplatform.com`. Those originals are 1,200–1,539 KB each. The card is drawn at
600×400, so a phone downloads roughly twenty times more pixels than it shows.

Measured today against the live page: the six cards above the fold cost **over a megabyte
before the first one is visible**. First Contentful Paint on a rural 4G connection is the metric
that matters here, and image bytes are the largest lever on it.

The same photograph already exists in the feed — nothing has to be photographed or re-uploaded.

## What the patch does

1. **`make_listing_thumbs.py` (new, 128 lines).** For each listing it takes the *same first photo
   the card already shows*, centre-crops only if the aspect is not already 3:2, and writes
   `assets/listings/thumbs/<slug>.webp` at **600×400, quality 82** (~40–83 KB). It records the
   source URL per slug in `data/listing-thumb-sources.json` and skips a thumbnail whose source
   photo has not changed, so a rebuild costs nothing when nothing moved.
2. **`content_listings.py`.** `_card_image(rec)` returns the local WebP when it exists and the
   MLS hotlink when it does not. A fresh clone or a brand-new listing still renders correctly —
   it is just heavy until the script runs.
3. **`build_meta.py`.** `/listings` and every `/listing/*` URL get `lastmod` = the MLS fetch date.
   Prices and status move when the feed is re-read, not when a template is edited, so a price
   change after the last build now has an accurate date in the sitemap.

## Order of operations — this matters

```
python3 mls_fetch_listings.py      # as today
python3 make_listing_thumbs.py     # new; must come after the fetch, before pages
python3 pages.py                   # and whatever else builds today
```

Thumbnails are generated **from the feed**, so running the script before the fetch produces
yesterday's photos.

## Acceptance checks

| Check | Expected |
|---|---|
| `ls assets/listings/thumbs/ \| wc -l` | `23` (one per published listing) |
| `du -ch assets/listings/thumbs/*.webp \| tail -1` | about **1.4 MB** in total |
| largest single thumbnail | **under 100 KB** |
| `grep -c 'assets/listings/thumbs' listings/index.html` | equals the number of cards (23) |
| any `/listing/<slug>` page | still hotlinks `cdn.photos.sparkplatform.com` — **unchanged** |
| `/sitemap.xml` | 24 listing URLs carry a `lastmod` of the fetch date |
| `python3 verify.py` | `ALL CHECKS PASSED` |

Run the site's own `verify.py` and `lint_html.py` after the build — both passed locally on this
change (`ALL CHECKS PASSED`; 0 defects across 87 files).

## Do not

- Do not copy the full-size photographs into the repo for the detail pages. Those stay hotlinked
  per the MLS display rules; the thumbnail is the single exception and it is a downscaled copy of
  Jackie's own listing photo.
- Do not remove the MLS fallback in `_card_image()` — without it, a listing that appears before
  the next script run has a broken card.
- Do not raise the quality above 82 or the width above 600. Measured at card size, 600×82 is
  visually indistinguishable and 53–83 KB; 900 px roughly doubles the bytes for no visible gain.

## If the patch will not apply

The live build may have drifted from `ac6fa205`. In that case the change is still three small
edits — `_card_image()` added next to `_card()` in `content_listings.py`, the `<img src>` on the
card switched to it, and the lastmod block in `build_meta.py`. Send the conflict and it will be
re-cut against the current file.
