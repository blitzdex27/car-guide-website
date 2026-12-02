# Car Guide — website

Public pages for Car Guide and Practice Lot: what each app is, its privacy policy and its support page. App Store
Connect and the apps link to them. Everything in this repository is public; the apps and their content live in
private repositories.

GitHub Pages serves `main` from the root at <https://blitzdex27.github.io/car-guide-website/>:

| Page | URL |
|---|---|
| Car Guide | <https://blitzdex27.github.io/car-guide-website/> |
| Car Guide's privacy policy | <https://blitzdex27.github.io/car-guide-website/privacy.html> |
| Car Guide's support | <https://blitzdex27.github.io/car-guide-website/support.html> |
| Practice Lot | <https://blitzdex27.github.io/car-guide-website/practice-lot/> |
| Practice Lot's privacy policy | <https://blitzdex27.github.io/car-guide-website/practice-lot/privacy.html> |
| Practice Lot's support | <https://blitzdex27.github.io/car-guide-website/practice-lot/support.html> |

Practice Lot is the iOS app: the web app's driving simulator on its own. Its pages name no carmaker and link to
nothing of Car Guide's, as the app itself names no carmaker.

## What's here

- `index.html`, `privacy.html` and `support.html`: Car Guide's pages, plain HTML.
- `practice-lot/`: Practice Lot's three pages, sharing the stylesheet and the icon.
- `style.css`: one stylesheet, light and dark, phone first.
- `icon.svg`: the app's icon, copied from the web app's `img/icon.svg`.
- `download-on-the-app-store.svg`: Apple's black "Download on the App Store" badge, exactly as Apple gives it, on
  Practice Lot's home page. Never recolour, crop, animate or resize it below 40 px tall; keep a quarter of its height
  clear around it, one per page, with Apple's credit lines in that page's footer (`docs/decisions.md`, 2026-12-02).
- `.nojekyll`: Pages serves the files as they are.

There's no build step, no script, no web font and nothing loaded from another site. To preview, open
`index.html` in a browser.

## Keeping it true

- Each privacy policy must match what its app does. When an app starts storing, sending or asking for anything
  new, update its `privacy.html` and its effective date in the same change, and update the App Privacy answers in
  App Store Connect.
- The support pages' answers name screens and buttons in the apps ("Reset my progress", "Vibration", Settings).
  Keep them in step with the apps.
- The contact address is `app.support@dekideks.com`.
