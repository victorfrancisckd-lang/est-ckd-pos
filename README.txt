EST CKD POS — PWA package

This folder contains the installable-web-app version of the EST CKD receipt maker.

Publish the CONTENTS of this folder to a public GitHub repository, then enable GitHub Pages.
The published site must use HTTPS. Open the GitHub Pages URL in Chrome on Android to install.

Files:
- index.html: receipt maker
- manifest.webmanifest: app identity and install settings
- sw.js: offline caching service worker
- icons/: app icons

Note: This is a Progressive Web App (PWA), not a signed APK. PWABuilder can package the hosted PWA into an Android package if needed. Android signing/distribution steps may be required.
