
# SHWN PWA Wrapper (Ready-to-Use)

This is a minimal, production-friendly **Progressive Web App** template tailored for **SHWN (Digipreneur Self-Help Women Network)**.

## What you get
- Installable app (Add to Home Screen)
- Offline support (app shell + offline page)
- Auto-update on deploy
- Basic online/offline indicator
- Install button when eligible

## How to use (non-tech friendly)
1) Download the ZIP and unzip it.
2) Replace the content in `index.html` <main> with your pages or links.
3) Replace images in `/assets` with your own logos.
4) Deploy the whole folder to any HTTPS host:
   - Netlify: Drag-and-drop the folder on app.netlify.com
   - Vercel: Use "Deploy Project" and select the folder
   - Firebase Hosting: `firebase deploy` (if you use Firebase)
5) Test:
   - Open on **HTTPS** (or `http://localhost`) → you should see an **Install** button on Android.
   - Go offline → you'll still see the cached app shell and `offline.html` when needed.

## Local testing (optional)
Any simple static server works. For example with Python:
```
cd shwn-pwa
python3 -m http.server 8080
# Then open http://localhost:8080
```

## Customize
- `manifest.json`: name, colors, icons
- `sw.js`: caching policy and version (CACHE_NAME)
- `styles.css`: theme
- `index.html`: content + routes

Have fun! 🚀
