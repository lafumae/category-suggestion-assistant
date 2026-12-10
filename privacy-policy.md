---
layout: default
title: "Privacy Policy — Category Suggestion Assistant"
---

_Last updated: 2026-12-05_

This policy covers the **Merzio for Shopify** Chrome extension as distributed through the Chrome Web
Store. It works inside the Shopify admin you are already signed in to. The Chrome Web Store build has
no Merzio account, no analytics or telemetry, and no connection to a Merzio server. It does talk to
Shopify (your own store). Beyond that it makes a few requests to other services when you use a specific
feature, and a few buttons simply open another website in a new tab with data in the address. Both kinds are
listed below, separately.

## The short version

- **Your Shopify data goes to Shopify, not to us.** The extension reads and changes your store through
  the Shopify Admin interface and its Admin GraphQL endpoint, using the session your browser already
  has. The developer receives none of it.
- **Requests the extension itself makes to someone other than Shopify** (listed under "Requests the
  extension makes"): the 17TRACK API lookup (your own API key), Judge.me review backup, and product images
  shown in the panel. Product Intelligence's web research is not available in this build: it needs a paired Merzio server, which this build does not have, so pressing Start Research sends nothing (sources you paste are analysed on your device).
- **Buttons that open another website in a new tab with data in the address** (listed under "Links you
  click"): WhatsApp (the customer's phone number), carrier and 17TRACK tracking pages (the tracking number),
  Google PageSpeed Insights (your storefront address), the Shopify App Store (your shop domain), and a
  `mailto:` draft (the customer's email). The extension does not see what those sites do with it.
- Nothing in this build is sent to the developer.
- **Data is cached on your device**, including — for the Orders and Customers toolkits — customer names,
  emails, phones and addresses that Shopify returned to you. It stays in your browser profile and is
  removed when you remove the extension.
- **It can act while you are away** in the limited ways you set up in advance (scheduled actions and
  jobs already in progress). It does not contact a developer server, browse your store on its own, or run if
Chrome is closed. While the Orders toolkit is open and visible it refreshes your order data from Shopify
about every 60 seconds (see "Background behaviour").

## What the extension does

When you are signed in to your own Shopify admin and viewing a product page, the extension can —
only when you click a button in its side panel — read that page and accept the suggestions Shopify's own
"Shopify Magic" feature is showing for that product (a product category, and product metafields),
then click Save. Previewing ("Dry-run") is the default and changes nothing; applying requires you
to tick a separate confirmation first.

It can also work through a list. On a Shopify admin product list page that you have filtered
yourself, pressing "Preview these" reads the product links the page is already showing and then
moves the tab through those products one at a time, reporting what it found for each and returning
you to the list. Nothing is changed until you read the results and press Apply, and Apply then
visits only the products the preview reported would change. A batch belongs to the tab you started
it in: other tabs, including tabs open on a different store, are left alone. To plan a batch the
extension may turn the pages of that same filtered list with the admin's own Next/Previous controls
(capped at 20 pages / 1,000 products, never leaving the filter you set).

Beyond Magic suggestions, the side panel offers toolkits for Products, Orders, Customers, Collections,
Discounts, Themes and Apps, a Quick Jump palette inside the admin, and tab grouping by store. Bulk changes
follow the same pattern — preview first, then apply on your confirmation, with an undo where the feature
offers one. Some single edits you make yourself are saved directly when you press Save (for example editing
an order's note), without a separate preview. They read and write through the Shopify Admin GraphQL endpoint
of the store you have open (see "Network connections" below).

One of those edits changes a customer's consent record: in the Customers toolkit you can mark a customer
as subscribed to (or unsubscribed from) email marketing. A subscribe is written to Shopify with the opt-in
level single opt-in (`SINGLE_OPT_IN`) and the current time as the consent time; an unsubscribe is written with
the current time and no opt-in level. Undoing such a change from the history writes back the opt-in level
Shopify held before it, with the current time as the consent time (Shopify does not accept an earlier time
than the record it already holds). The extension asks you to confirm every subscribe, with a separate warning
when the customer had unsubscribed, and also before an undo that would subscribe the customer again. It does not collect, verify or store proof of
the customer's consent itself, and it does not record where or how the customer agreed — use it only when the
customer has agreed to receive marketing in a way the law that applies to your store accepts, and keep your
own record of that agreement.

## What it reads

Only Shopify admin pages and your own store's Admin data, and only while you have asked it to run or
while a job you started or scheduled is still running.

- On a product page: the suggested and current category, whether metafield suggestions are pending,
  the product's ID and URL, and whether the admin confirmed the save.
- On list pages and through the Admin GraphQL endpoint: the products, orders, customers, collections,
  discounts, installed apps and themes that the toolkit you opened needs. For Orders and Customers this
  includes the customer name, email, phone and shipping or default address that Shopify returns.
- The URL, title and tab ID of your open tabs, to find the Shopify admin tab for a store and to group tabs.
- On a storefront (`*.myshopify.com`) tab, when you run the Theme / storefront scanner: the list of script
  addresses and a fixed list of well-known global names the page defines, to detect installed apps.
- A security token that the Shopify admin page itself holds (the CSRF token), so that requests the
  extension makes are accepted by Shopify as coming from your admin session. The extension's script on the
  admin page looks for it in the page's meta tags, page data and, as a last resort, in the page-readable
  `document.cookie` (a cookie named `csrf_token`, `_csrf` or `csrfToken`). It reads no other cookie, and the
  token is used only as a header on requests to Shopify.

It does not read the content of any other site's tabs, and it never sees your Shopify password or payment
credentials. The Chrome Web Store build does not request the `cookies` permission, so it cannot use Chrome's
cookie API or collect your Shopify session cookies; the browser attaches your signed-in session to requests
made to Shopify on its own. (The CSRF-cookie lookup above is the only cookie read, and it is a page-level
read, not the cookie API.)

## Network connections

### Requests the extension makes

| Recipient | What is sent | When | Why |
|---|---|---|---|
| Shopify (`admin.shopify.com`, `*.myshopify.com`) | GraphQL queries and changes for your store, including the data you are editing; requests carry your signed-in session and the CSRF token | When you use a toolkit, and later for scheduled or in-progress jobs | The extension's purpose: reading and changing your own store |
| Image hosts (normally `cdn.shopify.com`; any other host a product image URL points to; `images.unsplash.com` in the Demo Sandbox) | An ordinary image request (your IP address, the image URL) | When product or collection thumbnails are shown in the panel, and when on-device AI reads a product's pictures (non-Shopify image URLs are fetched as they are) | Showing thumbnails; the on-device model needs the picture |
| Shopify upload and result URLs (signed storage addresses that Shopify's own response names; the host is chosen by Shopify, not by the extension) | A bulk-operation file you prepared — the IDs and new values of the items you are changing, which for customer bulk changes are customer IDs — and a download of its results | When you start a bulk operation | Shopify's bulk operation flow |
| 17TRACK (`api.17track.net`) — optional | Up to 40 tracking numbers per request and the 17TRACK API key you entered | Only when you press the delivery check in the Orders toolkit, after you grant the optional permission | Real-time delivery status |
| Judge.me (`judge.me`) — optional | Your shop domain and a product's numeric ID, in the request address | Only when you run Product Reviews Backup | Reading a product's public review widget. Judge.me receives the request even if your browser then refuses to let the extension read the answer |
| The developer | Nothing | Never, in this build | No developer server, analytics, telemetry or error reporting exists in this build |

The store manifest holds no host permission for Judge.me, so whether the extension can read Judge.me's answer
depends on Judge.me's own cross-origin policy (unverified). Either way the request itself — your shop domain and
the product ID — has been sent to Judge.me. 17TRACK, Judge.me and Google have their own privacy policies and
are not operated by us.

### Links you click (the extension opens a page; it makes no API call)

These buttons open another website in a new browser tab. The extension builds the address, so the data below
is in the address the other site receives; it does not send an API request and does not read the result.

| Button | Where it goes | What is in the address |
|---|---|---|
| WhatsApp ("WA") on a customer | `https://wa.me/<number>` | the customer's full phone number in international form (the number Shopify holds, normalised with the address country) |
| Track on an order | the tracking address Shopify stores on the fulfillment, if there is one (any site your fulfilment app or carrier set); otherwise the carrier's tracking page (USPS, UPS, FedEx, DHL, Royal Mail, Japan Post and others the extension recognises) or `https://t.17track.net/en#nums=<number>` | the tracking number (for 17TRACK in the part after `#`, which the browser keeps to itself unless the page's script reads it); no API key |
| Google PageSpeed Insights (Themes) | `https://pagespeed.web.dev/analysis?url=` | your storefront address `https://<shop>.myshopify.com/` |
| Open Shopify App Store (Apps) | `https://apps.shopify.com/?surface_detail=admin_toolkit&shop=<shop>.myshopify.com` | your shop domain |
| Customer email on an order | your mail program, via a `mailto:` link | the customer's email address, a subject and a message body; the extension does not send it, you do |

## On-device AI

The AI Studio and Magic advisor features can use Chrome's built-in **Gemini Nano** model, which runs on
your device. Product text and images given to it are processed by your browser and are not uploaded by the
extension. A cloud AI route exists only in the separately distributed paired build (see "Paired builds"
below); the Chrome Web Store build cannot reach it.

## What it stores, and where

Everything is stored in your browser profile — `chrome.storage.local`, the extension's IndexedDB
database (`merzio_db`), and the side panel's local storage — and is never synced to a Google account.
That includes:

- run records: what was observed, what was accepted or changed, whether the save was confirmed, timings,
  a capped failure log, and snapshots used for undo;
- cached copies of the lists the toolkits show (products, orders, customers, collections, discounts,
  apps, themes) so they open quickly — for customers, the first 500; for orders, the customer name,
  email and shipping address Shopify returned;
- a Quick Jump search index in `chrome.storage.local` (up to 120 orders and 120 customers per store) that
  includes, for orders, the customer's name, email, phone, tracking numbers and total, and for customers the
  name, email, phone, tags, order count and amount spent, plus product, collection and discount names;
- Product Reviews Backup results while you work with them (reviewer names and review text);
- for orders, also a Korean Personal Customs Clearance Code (개인통관고유부호, `P` followed by 12 digits) if
  Shopify returned one in the order's custom attributes or note; the extension copies it into the order record
  (`pccc`) and the cached order keeps it together with the original note and custom attributes;
- the last `*.myshopify.com` tab you used — an admin page **or a storefront page on a `myshopify.com`
  address, including another store's** — its store handle, tab ID and full page address
  (`lastActiveShop`, `activeAdminTabId`, `lastAdminUrl`), and every store handle seen that way is added,
  with a last-seen time, to a local known-stores list (`merzio:known_stores`);
- your preferences, locale, schedules, background job state, and — if you enter one — your 17TRACK API
  key (in the side panel's local storage, in plain form, on your device).

Files you export (for example a reviews or catalogue export you save) are written where you choose and are not
removed with the extension; they are yours to delete.

Retention: caches are kept until they are replaced by a newer copy, trimmed by a feature's own cap, or
the extension is removed. We found no single "erase everything" control in the side panel, so removing the
extension is the way to delete all of it (Chrome removes the extension's storage and IndexedDB with it).
Quick Jump's index is pruned when a store's entity cache goes stale, and an empty list never overwrites an
earlier copy.
Chrome's `unlimitedStorage` permission is requested so that these local caches are not cut off by the
browser's default quota.

## Background behaviour

The extension has a background service worker. It exists to do the things below. It does not contact any developer server on a timer, but note the
visible-panel refresh described at the end of this section:

- fire the alarms you created: scheduled actions you set up (for example a flash-sale start and price
  revert), and a one-minute keep-alive while an AI or order job you started is still running;
- continue or resume an AI Studio or order job you started if Chrome restarts, and re-arm your schedules;
- show a desktop notification when a scheduled action, batch or job finishes or fails;
- watch tab changes **even when the side panel is closed**: when you switch to or load a tab, the worker reads
  that tab's address to see whether it is a Shopify page; for any `*.myshopify.com` address (admin or
  storefront, including other stores' storefronts) it records the store and the full page address and adds
  the store to the known-stores list (see "What it stores"), and unless you turn the setting off it
  automatically puts admin tabs into a per-store tab group. Other tabs' addresses are examined to be
  classified and are not kept;
- keep a repeating five-minute alarm, created when the extension is installed or started, whose only job is
  to flush a local report queue. In this build the queue is always empty and the flush does not touch the network
  request (it only does anything in the separate paired build).

- on install and every browser start, look for already-open Shopify admin tabs and start the Quick Jump
  palette in them (unless you switched Quick Jump off).

**While the Orders toolkit is open and visible** in the side panel (not the idle worker), the panel
refreshes Shopify order data and order diagnostics by itself about every 60 seconds, unless your Shopify API
budget is running low. It stops when you leave the toolkit or the panel is hidden.

Scheduled actions run only while Chrome is running and only on the store you scheduled them for. A scheduled
flash sale **changes your store on the timer you set**: at its start and end time the worker applies or reverts the
prices through Shopify's Admin endpoint without you pressing anything at that moment, and then notifies you.

## What it does not do

- It does not make changes you did not ask for: every run starts from a button press or from a schedule you
  created, and each batch shows a preview first (single edits you save yourself, such as an order note, are
  saved when you press Save).
- It does not send data to the developer, and the Chrome Web Store build contains no analytics, telemetry,
  advertising or tracking. The failure log stays in your browser.
- It does not read your Shopify session cookies or passwords and has no `cookies` permission; the only cookie
  read is the page-level CSRF-cookie fallback described under "What it reads".
- It does not load or execute remote code. All code ships inside the extension package.
- Nothing is sold or rented. Data goes only to the recipients and links listed in "Network connections", and
  only as described there.

## Permissions, and why each is needed

### Chrome Web Store build

This table is checked against the real manifest of the store build by an automated test.

| Kind | Entry | Why |
|---|---|---|
| permission | `storage` | Preferences, locale, run records, schedules and job state in your browser profile |
| permission | `unlimitedStorage` | Local caches of your product, order and customer lists and undo snapshots can exceed Chrome's default extension quota (we have not measured this) |
| permission | `sidePanel` | Shows the toolkits and batch progress beside your Shopify admin |
| permission | `tabGroups` | Groups your Shopify admin tabs by store |
| permission | `tabs` | Finds the admin tab for a store and reads its URL and title to keep the side panel in sync |
| permission | `notifications` | Tells you when a scheduled action, batch or background job finishes or fails |
| permission | `scripting` | Injects the extension's helper into Shopify admin tabs, reads the admin page's security token, accepts Magic suggestions on the page, and runs the storefront scanner on a `*.myshopify.com` tab |
| permission | `alarms` | Fires the schedules you create and keeps in-progress jobs alive |
| host | `https://admin.shopify.com/*` | The Shopify admin, where the extension's content scripts run and where Admin requests are sent |
| host | `https://*.myshopify.com/*` | Store-domain admin pages (`/admin`) and the storefront scanner |
| optional host | `https://api.17track.net/*` | Requested only when you use the 17TRACK delivery check; you can decline |

This build declares no `externally_connectable` entry: no web page can send it messages. It requests no
`cookies` permission and no host access beyond the three entries above.

### Paired builds

Server-connected ("paired") builds are not distributed through the Chrome Web Store. They request more
(`cookies`, access to all `http` and `https` sites, an `externally_connectable` channel) and send more data.
Their separate disclosure is in `docs/pairing-rollout.md` and applies only to a build that carries it.

## Your Shopify session

The extension works inside the session you are already signed in to. It never reads, stores or
transmits your Shopify password or session cookies (apart from the CSRF-token fallback described above). It calls the Shopify Admin GraphQL endpoint of the
store you have open, as the signed-in user, which is why it needs the admin hosts above.

## Who is responsible for the data

The data the extension works with is your store's data, and the customer details in it (names, emails,
phones, addresses, consent states) are your customers' personal data. You, the merchant, decide what is done
with them; the extension is a tool you run in your own browser, and in this build the developer receives none
of that data (see "Network connections"). Requests from your customers to see, correct or delete their data
should therefore go to you, and are handled in Shopify; removing the extension deletes every copy it kept in
your browser profile.

## Limited Use

The use of information received through this extension adheres to the
[Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/),
including its [Limited Use](https://developer.chrome.com/docs/webstore/program-policies/limited-use)
requirements. Data the extension handles is used only to provide the features described in this policy;
it is not sold, not used for advertising, not used to determine creditworthiness, and not transferred to
anyone except as listed under "Network connections" at your request. No person at the developer reads it,
because in this build none of it reaches the developer.

## Children

The extension is a tool for merchants operating a store and is not directed at children.

## Changes

If this policy changes, the "Last updated" date above changes with it, and the updated policy is
published at the same URL before the change takes effect.

## Contact

Questions about this policy or about what the extension does: **dlatjswo9@gmail.com**
