# First Air UK — Quote Generator PWA

Internal quote generator for First Air UK engineers. Works offline once installed.

## Files

```
firstair-quote/
├── index.html          ← Main app (self-contained)
├── manifest.json       ← PWA manifest
├── service-worker.js   ← Offline caching
├── icons/              ← App icons (all sizes)
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-192.png
│   ├── icon-384.png
│   └── icon-512.png
└── README.md
```

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `firstair-quote`)
2. Upload all files maintaining the folder structure above
3. Go to **Settings → Pages**
4. Under **Source**, select `main` branch and `/ (root)`
5. Click **Save**
6. Your app will be live at `https://yourusername.github.io/firstair-quote/`

## Install on Phone (PWA)

**iPhone / iPad:**
1. Open the GitHub Pages URL in Safari
2. Tap the Share button
3. Tap **Add to Home Screen**
4. Tap **Add**

**Android:**
1. Open the GitHub Pages URL in Chrome
2. Tap the install banner that appears, or tap the menu → **Add to Home Screen**

Once installed the app works fully offline.

## Features

- Quote Generator with live pricing
- Major Service / Minor Service / Filter Clean
- Residential & Commercial service types
- Automatic VAT calculation
- Travel cost input
- Branded PDF export
- Offline support
- Installable on iOS and Android
