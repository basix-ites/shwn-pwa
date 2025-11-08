# SHWN Microsite – PWA Wrapper (Ready-to-Use)

## Files
- index.html – main page with install button and SW registration
- manifest.json – app metadata (name, icons, theme)
- sw.js – service worker (offline + caching)
- offline.html – offline fallback page
- images/icon-192.png, images/icon-512.png – app icons

## How to Use (No Coding)
1) Upload all files to your hosting (Netlify, Vercel, Firebase Hosting, GitHub Pages, or any HTTPS server).
2) Visit the site in Chrome/Edge. You should see an "Install App" prompt or click the Install button.
3) Test offline by turning off internet and refreshing. You should see cached pages or the offline fallback.

## Notes
- Must be served over HTTPS for service workers to work (except on localhost).
- Change app name/theme in manifest.json; replace icons in /images/ if desired.
- To update, just re-upload files; users receive updates on next load.

Enjoy!