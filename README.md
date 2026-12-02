# Sean's Personal Homepage

A small, responsive personal homepage built as a standalone HTML file. There are no build tools or dependencies.

## Homepage instructions

The homepage is `index.html`. Edit that file to update the page:

- Change the browser tab title in `<title>` and the search description in the `meta` description tag.
- Update the eyebrow, greeting, introduction or quote, and footer text in the `<body>`.
- Adjust the inline CSS in the `<style>` block to change colors, spacing, typography, or layout.

Keep the content inside the existing `<main>` element, and preserve the viewport meta tag so the page scales correctly on mobile screens.

## Preview

Open `index.html` directly in a browser, or serve the project directory with any static file server. For example, if Python is installed:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish as your GitHub homepage

GitHub Pages uses a special repository name for a personal homepage. Your GitHub username is `bearhsiang`, so the repository must be named `bearhsiang.github.io` to publish at <https://bearhsiang.github.io>.

1. On GitHub, open this repository's **Settings → General** and rename it from `personal-site` to `bearhsiang.github.io`.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select the `main` branch and `/(root)` folder and save.
4. Wait for the Pages deployment to finish. The homepage will be available at <https://bearhsiang.github.io>.

The `index.html` file is already at the repository root, so no build step or extra configuration is needed. GitHub Pages publishes updates when changes are pushed to the selected branch. Renaming the repository changes its remote URL; update your local `origin` remote if Git does not redirect it automatically.

If you keep the repository named `personal-site`, you can publish it as a project site instead, at <https://bearhsiang.github.io/personal-site/>. Configure Pages the same way, using `main` and `/(root)`.
