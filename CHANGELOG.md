# Changelog

All notable changes to this project. Versions follow [semantic versioning](https://semver.org/): new features bump the minor version, fixes bump the patch version. The version shown in the app's sidebar comes from `APP_VERSION` in `js/core/constants.js` and must match the newest entry here (checked by `npm test`).

## Unreleased

## 2.4.3 (2026-12-22)

- The site has its own icon, in the browser tab and on the home screen (`icons/`).

## 2.4.2 (2026-11-16)

- Låda Glass 2.2.0 → 2.2.1: bug fixes only; the app's behaviour doesn't change.
  Vendored in `vendor/lada-glass/2.2.1/` (the 2.2.0 folder removed); `lada-glass.js` is vendored but
  still not loaded

## 2.4.1 (2026-11-12)

- Låda Glass 2.0.0 -> 2.2.0 (vendored in `vendor/lada-glass/2.2.0/`, the 2.0.0 folder removed): CSS
  fixes only; `lada-glass.js` is vendored but still not loaded, no new components adopted
- README screenshots in a grid with a caption under each image

## 2.4.0 (2026-11-11)

- Låda Glass family look, on Låda Glass 2.0.0 (vendored in `vendor/lada-glass/2.0.0/`; first
  vendored as 1.1.1, which is removed): glass surfaces on the Låda backdrop, Låda colours and type in
  both themes, via `css/lada.css` and the Bootstrap bridge. Chart and status colours are unchanged
- Låda Glass 2.0: the detail panel and navigation drawer get the 2.0 glass (faint gradient, 1 px
  edge, top light, layered shadow); larger control and card radii; a lit primary button; tables in
  `.table-responsive` get a rounded, clipping frame and a small uppercase header. Content panels
  stay without backdrop blur (WebKit on Linux timed out on the animated ridge chart).
  `lada-glass.js` is vendored but not loaded (no Låda Glass components are used). README
  screenshots retaken
- ESLint (flat config, with the no-unsanitized rule) as a dev-only tool; CI runs `npm run lint`
- Reviewed all 20 `innerHTML`/`outerHTML` sites (imported compare codes only reach the page escaped
  or through fixed lookups); unsafe DOM sinks are now lint errors. `icon()` escapes its class and label.
  Removed unused code

## 2.3.0 (2026-11-02)
- Works on phones: no sideways scrolling, charts rebuilt in HTML so their text stays readable, and hover boxes open with a tap (tap again to open the details).
- Accessibility: darker secondary text and accessible button colours so every view passes an automated WCAG 2.1 AA scan (axe-core) in light and dark mode.
- Comparison now uses result codes only: save up to 10 codes in this browser, load a code from a file, print or export a comparison. The older "snapshot" feature was removed.
- Sources re-checked: every cited source has been verified by hand and dated; dead and moved links fixed, three summaries corrected to say exactly what the source says.
- Cross-browser test suite (Chromium, Firefox, WebKit and two phone profiles) with an accessibility scan, and a source link checker.
- The live site is now published by CI only after all tests pass.

## 2.2.1 (2026-10-21)
- Plain-language result labels everywhere: Hidden by browser, Not in this browser, Needs permission, Start it yourself, Only servers see this, Didn't finish, Not run; protection tags Scrambled on purpose, Same as everyone, No protection found, Unclear; comparison labels Now hidden, Now revealed, Cannot compare. Internal status codes in exports and result codes are unchanged.

## 2.2.0 (2026-10-21)
- Version number in the sidebar, linked to this changelog.
- "How common is your value?" estimate for every result, plus "How identifying is this check?" using published per-attribute entropy (EFF Panopticlick, 2010) where available.
- New checks: browser UI language (built-in validation messages), font smoothing (subpixel anti-aliasing), Apple Pay availability, regional formats (first day of week, list and plural rules), gamepad API.
- Hover and focus boxes on the category bar chart and the fingerprint figure that show the checks and values behind each part.
- Plain-language rewrite of every check description.
- Learning center: more lessons and illustrations, and an interactive "your signals in bits" exercise.
- More micro-animations and graphics polish.

## 2.1.0 (2026-10-21)
- Result codes: copy the whole result as one text string (full or compact), paste an earlier code, and compare side by side with highlighted differences and filters.
- Every result can expand to show the actual data, what it means, why it matters and how to hide it.

## 2.0.0 (2026-10-19)
- First public release: 93 techniques, evidence-based company catalogue, signal explorer, comparison, privacy assessment, learning center, reports, tests and docs.
