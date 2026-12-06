# Public pages

`privacy.html`, `accessibility.html` and `support.html`: static pages, Hebrew first (right to left) with an English section below, no scripts, no trackers, light and dark style.

Before publishing, replace `{legal name}`, `{email}` and `{date}` in each file. To publish with GitHub Pages: put this folder's files in a repository, Settings -> Pages -> deploy from the branch and folder. Then put the two addresses in `PublicPages` (`App/SettingsView.swift`) so that the About screen shows the links, and give the privacy and support addresses to App Store Connect. Nothing here is published by the build.
