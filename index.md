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

It also works through a list. Filter the product list in your Shopify admin to whatever you want to
work on — "Category is not set", say — then preview the whole page in one go, read the results, and
apply them if they look right. It stays inside the filter you set, moves your own tab one product
at a time in front of you, and stops the moment you ask it to.

## How it behaves

- **Preview first.** Dry-run is the default and changes nothing; it reports what it found.
- **Applying is a separate, deliberate step.** You have to tick "allow changes" before the Apply
  button does anything.
- **It refuses when it is unsure.** If Shopify changes their markup and the extension can no longer
  identify the right control, it declines to click and says so, rather than guessing.
- **A save counts only when Shopify confirms it.** A greyed-out Save button is not treated as proof
  that anything was stored.

## How to get it

It is in a **private pilot**. The Chrome Web Store listing is unlisted, so searching the store will
not find it — you need the link. Email <dlatjswo9@gmail.com> with the name of your Shopify store and
we will send it to you, along with a short guide.

Some pilots are sent a package to install by hand instead, because those builds carry no monthly
cap. If that is what you were sent:

1. Unzip the folder somewhere permanent — `~/category-suggestion-assistant`, say. **Do not move or
   delete it afterwards**: Chrome loads the extension from that folder every time it starts.
2. Open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose the folder from step 1.
4. Pin it to the toolbar — click the puzzle-piece icon, then the pin beside "Category Suggestion
   Assistant for Shopify".

Chrome will then say that developer-mode extensions are running. That is what a hand-installed
extension looks like; it is safe to dismiss, and it comes back each time Chrome starts.

You will need Chrome 105 or newer, and a Shopify admin in English or Korean — other admin languages
are not supported yet.

## Privacy

The extension has no server, no account, and no analytics. It sends nothing anywhere; a record of
what it did stays in your browser until you delete it or export it yourself.

[Read the privacy policy](privacy-policy.html)

## Contact

<dlatjswo9@gmail.com>
