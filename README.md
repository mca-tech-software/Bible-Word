# Bible Word (v23)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture and master all 66 books of the Bible through interactive word puzzles, word-search maps, single-rotation **◔ Memory** drills, book scrambles, and voice-checked flashcards.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v23** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v23-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v23 |

---

## What's New in v23

* **Restored Phone Portrait Mode:** Removed the extra v22 phone-portrait shrinking so portrait mode returns to its clean default sizing (while keeping the optional per-device **Display Scale** in **⚙️ Settings → 🎨 Themes & Atmosphere**).
* **Height-Aware iPad Detection:** Tablet layouts now require **both** screen width (`700px+`) and height (`550px+`), preventing landscape phones from triggering oversized iPad tiles, cards, and wheels across any tab.
* **Dedicated Side-by-Side Phone Landscape Layout:** Rotating a phone to landscape switches **Verses** into a compact side-by-side layout—verse letters and preview on the left, collapsible **`🛠 Tools`** and a height-fitted Letter Wheel on the right—along with compact landscape spacing across **Books**, **Library**, **Cards**, and **Settings**.
* **Zero-Clip iPad Landscape:** Clamped the right-hand Letter Wheel to both column width and remaining vertical height (with perimeter-safe tile radius) so 10–12 letter wheels never clip, and preserved automatic long-word shrinking inside the left verse board and preview bar.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v23.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your phone or iPad and tap **Update** in the top banner (or run **⚙️ Settings → App Updates → Check for Updates**).
