# Handoff log

## 2026-12-02: Apple's App Store badge on Practice Lot's home page

- **Why:** Dexter: "let's add it", to Apple's badge in place of the red "Download Practice Lot from the App Store"
  button (the entry below).
- **What changed:**
  - `download-on-the-app-store.svg` (new): Apple's black badge, copied unchanged from Jade Gourd's website.
  - `practice-lot/index.html`: the badge, linked to the same App Store address, then "Free, for iPhone and iPad, with
    optional tips." The footer's trademark line is now Apple's credit lines for the badge.
  - `style.css`: `.store-badge` and `.store-note` in place of `.store` and `--on-accent`.
  - `README.md`: the badge file. Where it came from and Apple's rules: `docs/decisions.md`, 2026-12-02.
- **Where:** branch `claude/app-store-badge`, from `main` at 6c0ab8a, fast-forwarded into `main` at 4df9dbf and
  pushed at 16:53:59 (Dexter: "Publish now"). Its worktree is removed; the branch is kept.
- **Verified:** served locally, in light and dark, at 375 px and 1280 px: the badge loads at 143.6 × 48 px, 20 px
  clear above and 12 px below, no sideways scroll, no console messages, and only this site's files load.
- **Live** by 16:54:50: the home page has the badge, 48 px tall, linked to the App Store page, and
  `download-on-the-app-store.svg` is served with the same SHA-256 (10,804 bytes, `image/svg+xml`).
- **Next:** none here. Practice Lot's page on dekideks.com is that repo's work.

## 2026-12-02: Practice Lot's pages link to the App Store

- **Why:** Practice Lot 1.0.0 was released on the App Store on 2026-12-02. Dexter asked for its web page to link to
  it ("Link the Practice Lot web page to the App Store").
- **What changed:**
  - `practice-lot/index.html`: "Download Practice Lot from the App Store", with "Free, for iPhone and iPad, with
    optional tips", under the lead; Apple's trademark credit line in the footer.
  - `practice-lot/support.html` and `privacy.html`: "App Store" in the footer.
  - `style.css`: `.store`, and `--on-accent` for its text in light and dark.
  - Why a plain link and not Apple's badge, the wording and the link: `docs/decisions.md`, 2026-12-02.
- **Where:** branch `claude/app-store-link`, from `main` at 0e92eff, fast-forwarded into `main` at d501cec and
  pushed at 16:22 (Dexter: "Merge and push"). Its worktree is removed; the branch is kept.
- **Verified:** the three pages served locally, in light and dark, at 375 px and 1280 px: no sideways scroll,
  "App Store" on one line, no console messages, and only the page, `style.css` and `icon.svg` loaded. The link opens
  the App Store page for the visitor's country (the US and the Philippines checked).
- **Live** by 16:22:50: the three pages and `style.css` answer 200 with the new link and colour. On the live home
  page at 375 px, the button opens <https://apps.apple.com/us/app/practice-lot-steer-and-park/id6840018173>.
- **Next:** when 1.1.0 is released, "Its 24 drills" becomes 26.

## 2026-12-01: Practice Lot's home page says 24 drills

- **Why:** Practice Lot 1.0.0 goes to App Review as build 5, with the web app's three new Tricky spots drills
  (web-app fa4bc7f): 24 drills, 9 Basic and 15 Advanced. The page said 21. Dexter asked for the marketing, privacy
  and support pages to be reviewed before he submits.
- **What changed:** `practice-lot/index.html`, "Its 21 drills" to "Its 24 drills". Nothing else on the three pages
  needed changing: the launch screen and the new drills change nothing the privacy policy or support page says.
- **Verified:** the live pages read on 2026-12-01: all three load (200), and each gives app.support@dekideks.com.
- **Next:** none. Keep the pages in step with the app.

## 2026-11-28: Practice Lot's optional tips on its privacy and support pages

- **Why:** Practice Lot 1.0 offers three optional tips (consumable in-app purchases that unlock nothing) in its
  Settings, in the iOS app only. Dexter approved saying so on the two pages.
- **What changed:**
  - `practice-lot/privacy.html` gains "Optional tips": Apple handles the purchase, the app never sees payment details
    or who paid, sales reports show counts by country or region, and the app stores nothing about tips. The
    effective date is now 28 November 2026.
  - `practice-lot/support.html`: "Does it need the internet?" mentions tips, and two new answers cover what a tip
    gets you (nothing extra) and refunds (through Apple at reportaproblem.apple.com).
- **Facts from the app:** the web app's `js/tips.js` and `js/views/settings.js` (e71a9a9) and the iOS app's
  `Sources/App/Tips.swift`, which stores nothing.
- **Verified:** both pages at 375 px (light and dark, in a 375 px frame) and 1280 px: no sideways scroll, the new link
  works. App Privacy in App Store Connect stays "Data Not Collected".
- **Next:** none. Keep the pages in step with the app.

## 2026-11-27: Practice Lot's privacy policy and support pages

- **Why:** Dexter is setting up App Store Connect for Practice Lot and approved publishing its own privacy policy and
  support pages (`docs/decisions.md`).
- **What changed:** `practice-lot/index.html`, `privacy.html` and `support.html`, and the README's list of pages.
- **Facts from the app:** the privacy policy's list of what's kept comes from the web app's `js/store.js`, as the
  files Practice Lot loads use it (`editions/simulator.files` at the web app's review work, 32f5a11): the car it
  shows, the level of drills, and the Settings switches. It keeps no score. The support page's answers name
  Settings and its "Vibration" switch, and the handbooks the tips name.
- **Verified:** each page in light and dark at 375 px and 1280 px, served locally: no sideways scroll, the icon and
  stylesheet load, the links between the three pages work, and nothing is loaded from another site.
- **Next:** App Store Connect uses `practice-lot/privacy.html` (privacy policy), `practice-lot/support.html`
  (support) and `practice-lot/` (marketing). Keep them in step with the app.

## 2026-11-22: The privacy policy and support pages

Car Guide / website repository structure generated, then filled with the site App Store Connect and the app link to:
`index.html`, `privacy.html`, `support.html`, `style.css`, the app's icon and `.nojekyll`.

- The privacy policy says the app collects nothing, lists what it keeps on the device (from the web app's
  `js/store.js`), and covers links, support email, what Apple may share, children and changes.
- The support page answers: is it official, how accurate, not while driving, where progress is kept, starting
  over, offline use, and the simulator's vibration (with the app's "Vibration" switch).
