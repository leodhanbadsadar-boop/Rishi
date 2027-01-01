# Dhanbad Labour Department — Inspection Management Prototype

A single-page, browser-based inspection management prototype for local testing.

## Files

- `index.html` — complete application. It is self-contained; no build step or package installation is required.
- `README.md` — project and deployment instructions.
- `.gitignore` — ignores common local development files.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a current version of Chrome or Microsoft Edge.
3. Use sample/non-sensitive data while testing.

## Publish with GitHub Pages

1. Create a new repository on GitHub.
2. Upload **all files in this folder**, keeping `index.html` at the repository root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish and open the URL shown on the Pages settings screen.

## Data and privacy

- Application records are stored in the browser's IndexedDB on the device/browser where the app is used.
- GitHub Pages only hosts the static app; it does not provide database sync or central storage.
- Data is not automatically shared between devices or browsers.
- Export JSON backups regularly using the app's backup feature. Keep backups in a secure location.
- Do not enter Aadhaar numbers, bank account details, passwords, or other unnecessary sensitive personal data.

## Important limitations

- This is a prototype, not an officially approved department system.
- There is no server-side database, user authentication, role-based access, cloud sync, or multi-user collaboration.
- JavaScript syntax was checked, but full browser end-to-end testing has not been completed. Test save, resume, print, export, and restore workflows with dummy data before operational use.
- Verify applicable legal provisions and department procedures independently before issuing notices or taking enforcement action.

## Technology

Single-file HTML, CSS, and JavaScript. No build command or external package installation is required.
