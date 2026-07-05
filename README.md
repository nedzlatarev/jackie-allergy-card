# Jackie Allergy Card

A tiny static Progressive Web App for opening Jackie's allergy card from the iPhone Home Screen.

## Files

- `index.html` loads the full-screen allergy card.
- `styles.css` keeps the card centered, portrait-friendly, and uncropped.
- `manifest.webmanifest` defines the Home Screen app metadata.
- `service-worker.js` caches the app for offline use after the first successful load.
- `assets/allergy-card.png` is the allergy card image used by the app.
- `icons/` contains the Home Screen and manifest icons.

## Deploy To GitHub Pages

1. Create a GitHub repository named `jackie-allergy-card`.
2. Add these files to the repository, including `assets/allergy-card.png`.
3. In GitHub, open **Settings** > **Pages**.
4. Set **Source** to deploy from the main branch.
5. Open `https://USERNAME.github.io/jackie-allergy-card/` on the iPhone.
6. In Safari, tap **Share** > **Add to Home Screen**.

After the first successful load, the app shell, card image, and icons are cached for offline use.
