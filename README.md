# PROXY CLIENT — iPhone 16 Companion v0.3

## What this build is
A mobile-first Progressive Web App (PWA) for Safari on iPhone 16. It provides:
- 186 companion-side module preference switches;
- saved Bedrock server profiles stored locally on the iPhone;
- copyable server connection details;
- settings backup export/import;
- a home-screen app-like interface and offline cache when hosted over HTTPS.

## What it cannot do
This is not a native iOS network extension and does not run a persistent UDP proxy. Safari/PWA cannot act as an always-on Bedrock UDP relay, inject a ClickGUI into Minecraft, advertise a console LAN game, or create Microsoft/Xbox Friends sessions. Live proxying still requires a supported host device and a proper RakNet-aware proxy implementation.

## Install on iPhone
The PWA must be hosted from an HTTPS website for Add to Home Screen and service-worker offline caching:
1. Upload the contents of this folder to a static HTTPS host such as GitHub Pages.
2. Open the published `index.html` URL in Safari.
3. Tap Share → Add to Home Screen.
4. Open PROXY CLIENT from the Home Screen.

You can also open `index.html` directly to preview it, but offline PWA installation/service-worker features require HTTPS.

## Data and privacy
Server profiles and module preferences use Safari localStorage on this iPhone. Export a backup before clearing Safari website data. The app does not send those values to a server.

## Files
- `index.html` — app interface and local functionality
- `assets/modules.json` — 186 module definitions
- `manifest.webmanifest` — PWA metadata
- `sw.js` — offline asset cache
