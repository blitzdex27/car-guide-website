# Decisions

Newest first. Record the date and reason for each decision.

## 2026-11-22: A small public site for the privacy policy and support

App Store Connect needs a public privacy-policy URL and a support URL, and the app links to both. The app and its
content stay in private repositories, so these pages get their own public repository, served by GitHub Pages from
`main`. Dexter chose this over hosting the pages elsewhere.

- Plain HTML with no scripts, analytics or third-party requests, so the site itself collects nothing either.
- The public contact address is `app.support@dekideks.com`, Dexter's choice.
- The pages say Car Guide is independent and not endorsed by any carmaker (App Review Guidelines 4.1 and 5.2).
