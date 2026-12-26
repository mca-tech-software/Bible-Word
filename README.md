# Bible Word (v22)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture and master all 66 books of the Bible through interactive word puzzles, word-search maps, single-rotation **◔ Memory** drills, book scrambles, and voice-checked flashcards.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v22** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v22-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v22 |

---

## What's New in v22

* **All-Tab Portrait Phone Scaling:** Scales the root typography, cards, buttons, chips, flashcards, Library pills, Word Search grids, and Letter Wheel proportionally across all 5 tabs on portrait phones while leaving iPad and landscape layouts full-sized.
* **Per-Device Display Scale (`⚙️ Settings → 🎨 Themes & Atmosphere`):** Adjust the overall UI scale (`70%`–`120%`, with **75% / 85% / 100% / 115%** presets) independently on each device. Saved locally per device so restoring a `.json` backup from your iPad never overwrites your phone's size.
* **Live Height-Fit Letter Wheel:** Measures the exact vertical space remaining below the tools in portrait mode and sizes the wheel to fit on screen—with a mathematically clamped tile radius so outer letters never clip past the wheel perimeter.
* **Zero-Clip Long Words & Preview Bar (iPad & Phone):** Dynamically scales down tile widths on extra-long words (10+ letters) and wraps/shrinks the typed-letter preview bar so every letter stays 100% visible inside the board on both portrait iPad and portrait phone screens.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v22.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your phone or iPad and tap **Update** in the top banner (or run **⚙️ Settings → App Updates → Check for Updates**).
