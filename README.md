# Rainbow Catch — installable Chrome game

## Files
- `index.html` — the game
- `manifest.webmanifest` — app name, display mode and install icons
- `service-worker.js` — offline caching
- `icons/icon-192.png` and `icons/icon-512.png` — app icons

## Publish with GitHub Pages
1. Create a GitHub repository named `rainbow-catch`.
2. Upload the contents of this folder to the repository root (not the ZIP itself).
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site.

## Install on Android Chrome
1. Open the published HTTPS GitHub Pages address in Chrome.
2. Open Chrome's three-dot menu.
3. Tap **Install app** or **Add to Home screen**.
4. Confirm. Rainbow Catch should then launch in its own app-style window.

## Notes
- PWA installation requires an HTTPS host (GitHub Pages provides HTTPS).
- The service worker caches the game and icons after the first successful visit.
- The game requests screen wake lock while actively playing where the browser/device supports it. Android battery settings and browser policy can still affect screen behaviour.
