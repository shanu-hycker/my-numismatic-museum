# My Numismatic Museum

A responsive, installable Progressive Web App for cataloguing a personal coin collection.

## Run locally
- Simplest: use VS Code Live Server, or run `python -m http.server 8000` in this folder and open http://localhost:8000.
- The app works without a backend. Records and images are stored in this browser's local storage.
- Export a JSON backup regularly. Import that JSON on another browser/device to transfer your collection.

## Install on phone
For PWA installation, host the folder on an HTTPS static host (for example GitHub Pages, Netlify, or Vercel).
- Android Chrome: open the HTTPS site > menu > Install app / Add to Home screen.
- iPhone Safari: Share > Add to Home Screen.

## Deploy (GitHub Pages)
Push to the `main` branch of a GitHub repo, then go to **Settings → Pages → Source: GitHub Actions**. The included workflow publishes the site at `https://<username>.github.io/<repo>/` on every push.

## Important limitations of this starter build
- No account login or automatic cloud sync yet.
- Data is stored per browser/device. Clearing browser site data can erase the collection.
- Export backups regularly and keep a second copy somewhere safe.
- Large photos use browser storage; use compressed images. Photos are auto-resized to 900px JPEG before saving.
- Valuations and identification are manually entered; do not treat estimated value as an appraisal.

## Files
- `index.html`: complete application UI and CRUD logic
- `manifest.webmanifest`: install metadata
- `sw.js`: offline app shell (network-first, so updates appear immediately)
- `icon.svg`, `icon-*.png`: app icons


## GitHub Pages deployment checklist
1. Create a GitHub repository (for example `my-numismatic-museum`).
2. Upload the **contents of this folder** to the repository root. `index.html` must appear beside `manifest.webmanifest`, not inside another nested folder.
3. Do not upload the `.git` folder from any local copy.
4. In repository Settings → Pages, set Source to **GitHub Actions**.
5. Confirm the workflow at `.github/workflows/pages.yml` runs successfully in the Actions tab.
6. Open the URL shown under Settings → Pages. For a project repository it normally follows `https://USERNAME.github.io/REPOSITORY/`.

This application stores records in the current browser's local storage. It does not provide accounts or automatic cloud sync. Keep JSON backups.
