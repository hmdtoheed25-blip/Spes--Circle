SPES CIRCLE — PWA PACKAGE

Files:
- index.html: your original app UI and logic, with PWA install support added.
- manifest.webmanifest: app name, display mode, theme, and icons.
- sw.js: service worker for caching the app shell and same-origin files.
- icons/: app icons made from the artwork already embedded in your HTML.

IMPORTANT:
This is an installable web app (PWA), not a native App Store / Play Store app.
It must be hosted on an HTTPS website for installation. GitHub Pages is one free option.

After hosting:
iPhone: open the HTTPS link in Safari > Share > Add to Home Screen.
Android: open the HTTPS link in Chrome > menu > Install app (or Add to Home screen).

The original interface and app JavaScript have been preserved. Online services such as Google Fonts still need internet. Offline behavior is limited to the cached app shell and same-origin assets; it does not create a live donor database, authentication backend, or push notifications.
