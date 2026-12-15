# Public pages

`index.html` (landing page, English, with the App Store link, screenshots in `assets/`, the self-hosted Rubik font `assets/rubik-latin.woff2` and `og-image.png` for link previews) plus `privacy.html`, `accessibility.html` and `support.html`: static pages, English first with a Hebrew (right to left) section below, light and dark style. Only index.html loads scripts (MailerLite signup form and Google reCAPTCHA); the other pages have none.

Before publishing, replace `{legal name}`, `{email}` and `{date}` in each file. To publish with GitHub Pages: put this folder's files in a repository, Settings -> Pages -> deploy from the branch and folder. Then put the two addresses in `PublicPages` (`App/SettingsView.swift`) so that the About screen shows the links, and give the privacy and support addresses to App Store Connect. Nothing here is published by the build.
