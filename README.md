# Atlantis Project & Pearl Tracker

A browser-only project and pearl tracker that can be hosted on GitHub Pages. It
does not require a userscript manager, a server, or an Atlantis login.

## GitHub Pages setup

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`, then save.
4. Open the Pages URL GitHub reports (usually
   `https://ethank511.github.io/atlantis-pearl-tracker/`).

## Use and data

Open the **Project & Pearl Tracker** button, then add projects or import a
tracker JSON export. Project data and calculator settings are stored in the
current browser's local storage. Use **Export JSON** periodically to back up
your data or move it to another browser.

To move data from the userscript version, use its **Export JSON** button and
then import that downloaded file into the Pages app.

The app cannot automatically read your logged-in Atlantis pages: browsers block
cross-origin access from a GitHub Pages site to Atlantis. Project details must
be entered manually or loaded from a JSON export. No project data is sent to
GitHub Pages or another server.
