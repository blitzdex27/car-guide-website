# Car Guide — website

Car Guide's public pages: what the app is, its privacy policy and its support page. App Store Connect and the app
link to them. Everything in this repository is public; the app and its content live in private repositories.

GitHub Pages serves `main` from the root at <https://blitzdex27.github.io/car-guide-website/>:

| Page | URL |
|---|---|
| Home | <https://blitzdex27.github.io/car-guide-website/> |
| Privacy policy | <https://blitzdex27.github.io/car-guide-website/privacy.html> |
| Support | <https://blitzdex27.github.io/car-guide-website/support.html> |

## What's here

- `index.html`, `privacy.html` and `support.html`: plain HTML.
- `style.css`: one stylesheet, light and dark, phone first.
- `icon.svg`: the app's icon, copied from the web app's `img/icon.svg`.
- `.nojekyll`: Pages serves the files as they are.

There's no build step, no script, no web font and nothing loaded from another site. To preview, open
`index.html` in a browser.

## Keeping it true

- The privacy policy must match what the app does. When the app starts storing, sending or asking for anything
  new, update `privacy.html` and its effective date in the same change, and update the App Privacy answers in
  App Store Connect.
- The support page's answers name screens and buttons in the app ("Reset my progress", "Vibration"). Keep them in
  step with the app.
- The contact address is `app.support@dekideks.com`.
