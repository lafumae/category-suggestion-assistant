---
layout: default
title: Category Suggestion Assistant
---

# Category Suggestion Assistant

A Chrome extension for Shopify merchants.

Shopify already suggests a **product category** and **product metafields** for your products —
that is Shopify Magic. Accepting those suggestions means opening each product and clicking through
them one at a time. This extension does that clicking for the product you are looking at.

It accepts only what Shopify itself proposes. It never invents a category, never replaces a
category you already chose, and never deletes anything.

## How it behaves

- **Preview first.** Dry-run is the default and changes nothing; it reports what it found.
- **Applying is a separate, deliberate step.** You have to tick "allow changes" before the Apply
  button does anything.
- **It refuses when it is unsure.** If Shopify changes their markup and the extension can no longer
  identify the right control, it declines to click and says so, rather than guessing.
- **A save counts only when Shopify confirms it.** A greyed-out Save button is not treated as proof
  that anything was stored.

## Privacy

The extension has no server, no account, and no analytics. It sends nothing anywhere; a record of
what it did stays in your browser until you delete it or export it yourself.

[Read the privacy policy](privacy-policy.html)

## Status

In private pilot. Not yet published on the Chrome Web Store.

## Contact

<dlatjswo9@gmail.com>
