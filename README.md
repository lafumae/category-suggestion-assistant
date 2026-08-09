# category-suggestion-assistant (public site)

The public pages for the Category Suggestion Assistant Chrome extension: a short description and the privacy
policy the Chrome Web Store listing points at.

The extension's source lives elsewhere; this repository exists so the privacy policy has a stable
public URL, which the store requires.

`privacy-policy.md` is **generated**. Its source of truth is `docs/privacy-policy.md` in the
extension repository; do not edit it here. Regenerate it there with:

    node scripts/sync-privacy-policy.mjs

then commit and push the result here — pushing is what publishes it. The transform drops the H1
(the layout supplies the title) and **every HTML comment**, which is the load-bearing part: the
source keeps sections for features that are written but not shipped as comments, and a comment on a
public page is still published to anyone who views source.

Copying it by hand is what the rule used to say, and it drifted anyway — on 2026-08-09 the page here
was three days and one audit behind, still telling merchants the extension "never pages through your
catalogue" after the shipped build had learned to. `lib/privacy-policy.test.js` in the extension
repository now fails when the two disagree, provided this repository is checked out beside it.

`index.md`'s "How to get it" section is linked directly from the app's Run screen (`#how-to-get-it`),
so renaming that heading changes where merchants land.
