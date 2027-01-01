# Dhanbad Labour Department — Android PWA

Installable, single-device labour inspection app. No build tools or package installation required.

## Publish on GitHub Pages
1. Create a public or private GitHub repository.
2. Upload every item in this folder to the repository root. Keep `index.html`, `manifest.json`, and `service-worker.js` at the root.
3. Go to **Settings → Pages → Deploy from a branch**. Select `main` and `/(root)`, then Save.
4. Open the published HTTPS URL in Chrome on your Android phone.

## Install on Android
1. Open the GitHub Pages URL in Chrome.
2. Tap the three-dot menu and choose **Install app** (or **Add to Home screen**).
3. Confirm. Launch the app using the new home-screen icon.
4. Open it once while online so the service worker can cache the app shell.

## Local data and backup
- Inspection data is stored in IndexedDB in the installed app's browser storage on this Android device.
- The service worker caches the app shell for offline opening after the first successful online load.
- App data is not synced to GitHub or another phone. Do not clear Chrome/site storage or uninstall the app before exporting a backup.
- Use the app's JSON backup/export feature regularly and keep the backup in a secure location (for example, a protected folder in Drive). Test restore with dummy data first.
- Browser storage can be cleared by Android/Chrome or reclaimed under storage pressure; this is not a substitute for backup.

## Validation status
JavaScript syntax validation is required before operational use; full Android end-to-end testing has not been completed. Test installation, offline launch, save/resume, print, export, and restore using dummy data.

## Privacy and operational caution
This is a local-first prototype, not an officially approved department system. Avoid Aadhaar, bank details, passwords, and unnecessary sensitive worker data. Verify legal provisions and department procedures independently before issuing notices or taking enforcement action.
