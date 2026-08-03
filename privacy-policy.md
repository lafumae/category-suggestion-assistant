---
layout: default
title: "Privacy Policy — Category Suggestion Assistant"
---



_Last updated: 2026-08-03_

This policy covers the **Category Suggestion Assistant** Chrome extension. It is short because
the extension does very little with data: it has no server, no account, and no analytics.

## The short version

**The extension sends nothing anywhere.** There is no backend to send it to. Everything it reads
stays in the browser tab it read it from, and everything it records stays in that browser profile
until you delete it.

## What the extension does

When you are signed in to your own Shopify admin and viewing a product page, the extension can —
only when you click a button in its popup — read that page and accept the suggestions Shopify's own
"Shopify Magic" feature is showing for that product (a product category, and product metafields),
then click Save. Previewing ("Dry-run") is the default and changes nothing; applying requires you
to tick a separate confirmation first.

## What it reads

Only the currently open Shopify admin product page, and only while you have asked it to run:

- the product's suggested and current category
- whether metafield suggestions are pending, and the label describing them
- the product's numeric ID and URL, taken from the address bar
- whether the Save action was confirmed by the admin UI

It does not read any other tab, any other site, or any part of the Shopify admin outside the
product page you are on. It does not read your Shopify password, payment details, customer data,
or order data.

## What it stores, and where

The extension writes a record of each run — what it observed, what it accepted, and whether the
save was confirmed — using the browser's `chrome.storage.local` API. That storage is:

- **local to your browser profile.** It is not synced to a Google account and not transmitted.
- **readable and removable by you.** The popup has an "export" button that writes the entire
  history to a JSON file you choose to save. Removing the extension deletes the storage with it.

These records exist so you can see what was changed, and so you can send them to us if you are
taking part in a pilot — which happens only if you export the file and send it yourself.

## What it does not do

- No data is transmitted to the developer or to any third party.
- No analytics, telemetry, crash reporting, advertising, or tracking of any kind.
- No cookies are set or read by the extension.
- No remote code is loaded or executed. All code ships inside the extension package.
- Nothing is sold, rented, or shared. There is no recipient to share with.

## Permissions, and why each is needed

- **`storage`** — to keep the run history described above, in your browser only.
- **Host access to `https://admin.shopify.com/*`** — the extension has to read and click within the
  Shopify admin product page to do its one job. This is the narrowest host it can be given; it has
  no access to any other site.

There is no background service worker: nothing runs when you are not using it.

## Your Shopify session

The extension works inside the session you are already signed in to. It never sees, stores, or
transmits your Shopify credentials or session cookies, and it does not use the Shopify API.

## Children

The extension is a tool for merchants operating a store and is not directed at children.

## Changes

If this policy changes, the "Last updated" date above changes with it, and the updated policy is
published at the same URL before the change takes effect.

## Contact

Questions about this policy or about what the extension does: **dlatjswo9@gmail.com**
