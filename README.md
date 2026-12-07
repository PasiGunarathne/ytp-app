# ytp-app

Public pages for **ytp (YouTube Publisher)**, a personal desktop tool that publishes videos to the developer's own YouTube channels.

These pages exist because Google's OAuth consent screen needs a public home page, privacy policy and terms before the app can be set to "In production".

| Page | URL |
|---|---|
| Home | https://pasigunarathne.github.io/ytp-app/ |
| Privacy policy | https://pasigunarathne.github.io/ytp-app/privacy.html |
| Terms of service | https://pasigunarathne.github.io/ytp-app/terms.html |

## What's here

- `index.html`: what ytp is and who it's for.
- `privacy.html`: the YouTube permissions it asks for (`youtube.upload`, `youtube.force-ssl`), how the data is used and stored, and how to remove access.
- `terms.html`: short terms of use.

Plain static HTML, served by GitHub Pages from the `main` branch root. No build step, scripts, tracking or third-party resources.

The ytp source code is not in this repository.

## Updating

Edit the HTML, commit, and push to `main`. GitHub Pages redeploys in a minute or two. If what ytp does with Google data changes, update `privacy.html` and its "Last updated" date in the same change.
