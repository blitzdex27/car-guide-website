# Decisions

Newest first. Record the date and reason for each decision.

## 2026-12-02: Practice Lot's home page shows Apple's App Store badge

Dexter: "let's add it", to Apple's "Download on the App Store" badge in place of the red button below. This replaces
that entry's "a plain link, not the badge" and its look; its wording and its link stay.

- **The file** is `download-on-the-app-store.svg`, Apple's black badge (US-UK), byte for byte the copy on Jade
  Gourd's website (medicine-tracker `web/images/`, 10,804 bytes, SHA-256 `a26fc5b3…b99f`). Dexter downloaded it from
  Apple with its licence on 27 November. The licence covers the badge for any of his apps on the App Store while he's
  in the Developer Program, so Practice Lot needs no new download. It's served from here, so the site still loads
  nothing from another site.
- **Apple's rules** (the marketing guidelines, read 2026-12-02), and how the page meets them:
  - Unmodified, with its grey border: the file is unchanged, with no effects or hover change. Black in dark mode
    too, as Jade Gourd's site does: Apple's preferred badge, and its border keeps it clear on the dark page.
  - At least 40 px tall onscreen: 48 px tall and 143.6 px wide, at 375 px and 1280 px.
  - Clear space of a quarter of its height, 12 px: 20 px to the line above, 12 px to the line below, 16 px to the
    page's edge on a phone.
  - One badge per layout, not the dominant artwork: the home page has the only one, under the opening words.
    Support and the privacy policy keep the "App Store" link in their footers.
  - "When the App Store badge is used, credit both Apple and the Apple Logo": the home page's footer has Apple's
    credit lines, in the words Jade Gourd's site and the dekideks site use.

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
