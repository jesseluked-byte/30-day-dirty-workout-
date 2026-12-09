30 DAY TRAINING TRACKER — INSTALLATION NOTES

Files:
- index.html: the app
- manifest.webmanifest: Android install metadata
- sw.js: offline caching after first load

IMPORTANT:
This is a Progressive Web App (PWA). To install it as an app on your Galaxy S26 Ultra,
the files must be served from a secure HTTPS website. Opening index.html directly from
Downloads will let you use it in a browser, but will not provide the full install/offline
experience.

Simple hosting route:
1. Create a free account at GitHub and create a new public repository.
2. Upload index.html, manifest.webmanifest and sw.js to the repository's root.
3. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
4. Wait for GitHub Pages to publish the HTTPS address.
5. Open that address in Samsung Internet or Chrome on your Galaxy S26 Ultra.
6. Browser menu > Add page to > Home screen / Install app (wording varies).
7. Launch it from the new home-screen icon.

DATA:
Workout completion and logs are saved in local browser storage on that phone.
They do not automatically sync to another device. Use “Export my training log” inside
the app to save a JSON backup periodically. Clearing browser/site data can erase logs.

SAFETY:
The app contains a conservative starter programme, not medical clearance. Given recurring
lower-back pain and previous back surgery, seek physiotherapist guidance before progressing
loaded exercises. Stop if symptoms worsen or neurological symptoms develop.
