# OpenAtlas — GitHub Pages Deployment Package

OpenAtlas is a zero-tracking, offline-ready pocket companion combining open maps, heritage guides, live weather/satellite overlays, and civic essentials.

## Included Files
- `.nojekyll` — Allows GitHub Pages to serve `.well-known/assetlinks.json`.
- `.well-known/assetlinks.json` — Digital Asset Links template (replace SHA-256 placeholders with your Play App Signing & local keystore fingerprints).
- `manifest.webmanifest` — PWA manifest for Bubblewrap / Android TWA.
- `sw.js` — Offline-first service worker.
- `privacy.html` — Public Privacy Policy page required by Google Play.
- `icons/icon-192.png` & `icons/icon-512.png` — Placeholder app icons.
- `.gitignore` — Prevents accidentally committing signing keys (`*.keystore`, `*.jks`) or build outputs.

## Next Step
1. Add your exported **`index.html`** from the OpenAtlas canvas into the root of this folder.
2. Upload all files to your public GitHub repository (`yeshwanthguru/openatlas`).
3. Enable **Settings → Pages → Deploy from branch (`main`)**.
4. Run `bubblewrap init --manifest=https://yeshwanthguru.github.io/openatlas/manifest.webmanifest` and `bubblewrap build`.
