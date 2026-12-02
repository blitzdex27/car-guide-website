# Decisions

Newest first. Record the date and reason for each decision.

## 2026-12-02: Practice Lot's pages link to the App Store with a plain link, not Apple's badge

Practice Lot 1.0.0 is on the App Store (released 2026-12-02), so its home page says where to get it, and the privacy
and support pages' footers link there too. Dexter asked for the link.

- **A plain link, not the "Download on the App Store" badge.** Apple's Marketing Resources and Identity Guidelines
  (read 2026-12-02, <https://developer.apple.com/app-store/marketing/guidelines/>):
  - The badge artwork is downloaded only after accepting Apple's App Store Marketing Artwork License Agreement, an
    agreement for the developer account, which is Dexter's to accept.
  - Its embeddable code from Apple's marketing tools loads the badge from Apple's server, and this site loads
    nothing from another site.
  - A badge needs credit lines for Apple and the Apple logo.

  A text link needs none of this. If Dexter wants the badge later, he accepts the licence and downloads it, and the
  badge goes in as a local file at 40 px high or more, with clear space of a quarter of its height, unmodified.
- **The wording follows Apple's rules for text:** "App Store" with capitals, "from the App Store" (not "at the App
  Store"), and "for iPhone and iPad". "App&nbsp;Store" is kept on one line.
- **One credit line,** on Practice Lot's home page: "Apple, App Store, iPad and iPhone are trademarks of Apple Inc.,
  registered in the U.S. and other countries." Apple asks for credit lines worldwide, once per site, listing the
  trademarks it uses; no ™ or ® symbols, which are for U.S.-only material. Car Guide's own pages aren't changed.
- **The link has no country:** `https://apps.apple.com/app/practice-lot-steer-and-park/id6840018173`. Apple sends
  each visitor to their own storefront (the US and the Philippines checked). Practice Lot isn't sold in the EU or
  China mainland, so a visitor there gets Apple's "not found" page; the site doesn't list countries, which can
  change.
- **The look:** a full-width button in the accent colour, with "Free, for iPhone and iPad, with optional tips"
  under it. It isn't styled like Apple's badge. Its text is white on the light accent (about 5.9:1) and near-black
  on the dark one (about 6.1:1), through a new `--on-accent` colour.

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
