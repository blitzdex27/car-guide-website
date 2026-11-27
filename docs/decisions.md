# Decisions

Newest first. Record the date and reason for each decision.

## 2026-11-27: Practice Lot's pages, in `practice-lot/`

The iOS app is now Practice Lot, the web app's driving simulator on its own (the web app's decision of 2026-11-25).
Its App Store record needs its own privacy-policy and support URLs, so it gets its own three pages here. Dexter
approved publishing them on 2026-11-27, while setting up App Store Connect.

- They sit in `practice-lot/` beside Car Guide's, with the same stylesheet, icon (the steering wheel the app uses)
  and contact address.
- They name no carmaker and link to nothing of Car Guide's, because Practice Lot names no carmaker anywhere. So
  there's no independence notice; the support page says the car is made up, not any real model.
- Car Guide's pages are unchanged.

## 2026-11-22: A small public site for the privacy policy and support

App Store Connect needs a public privacy-policy URL and a support URL, and the app links to both. The app and its
content stay in private repositories, so these pages get their own public repository, served by GitHub Pages from
`main`. Dexter chose this over hosting the pages elsewhere.

- Plain HTML with no scripts, analytics or third-party requests, so the site itself collects nothing either.
- The public contact address is `app.support@dekideks.com`, Dexter's choice.
- The pages say Car Guide is independent and not endorsed by any carmaker (App Review Guidelines 4.1 and 5.2).
