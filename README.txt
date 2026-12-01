WHAT PWA
========

Deployment location:
https://easylandx.github.io/what/

Upload every file in this folder to the GitHub repository's /what/ directory,
keeping the filenames and folder structure unchanged.

Required files:
- index.html
- manifest.json
- sw.js
- icon-192.png
- icon-512.png
- icon-192.webp
- icon-512.webp
- easyi.webp

Installation:
1. Deploy the files to the /what/ directory on GitHub Pages.
2. Open https://easylandx.github.io/what/ using HTTPS.
3. On Android/desktop Chrome or Edge, use the browser's Install app option.
4. On iPhone/iPad Safari, use Share > Add to Home Screen.

The app has its own manifest identity (/what/) and service worker scope (/what/).
Its cache is namespaced as what-pwa-* and the worker only handles requests inside
/what/, so it does not clear or intercept EasyLandX or other apps on the same domain.

The EasyLandX logo in the header is only a link to https://easylandx.github.io/.
The What icon remains the app icon and PWA identity.
