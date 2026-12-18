# Challan Manager — app launcher

Installable launcher for the **Delivery Challan Manager** Google Apps Script web app.
It gives the app a home-screen icon (white "DCM" on blue) and opens it full screen.
The app itself runs on Google; nothing here stores data.

| File | Purpose |
|---|---|
| `index.html` | Opens the app full screen; shows a splash, and a message when offline |
| `manifest.webmanifest` | App name, colours and icons used when installing |
| `sw.js` | Keeps the launcher on the phone so it opens offline |
| `icons/` | Home-screen, Android, iPhone and browser-tab icons |

**If the Apps Script deployment URL ever changes:** edit `APP_URL` near the
bottom of `index.html`, then raise the version in `sw.js`
(`dcm-launcher-v1` → `dcm-launcher-v2`).

Deploying a *new version* of the same Apps Script deployment keeps the same URL,
so normal app updates need no change here.
