# Non-Parametric Statistics site

1. Open this folder in VS Code (File > Open Folder).
2. Install the "Live Server" extension, then right-click index.html > Open with Live Server.
   (Or just double-click index.html. No build step or install needed.)
3. Edit `index.html` for the site content, design, test entries and calculators.

Notes: all example data are simulated. Fonts load from Google Fonts when online.

## Publish with GitHub Pages

This is a static HTML site; no build step or dependencies are required. The workflow in `.github/workflows/pages.yml` deploys the site when changes are pushed to `main`.

1. Create a public GitHub repository and add these project files.
2. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
3. Push to `main` (or run **Deploy static site to GitHub Pages** from the Actions tab).
4. When the workflow completes, open the Pages URL shown in **Settings → Pages**.
