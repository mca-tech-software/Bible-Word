# Bible Word (v25)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture, master all 66 books of the Bible, and track your daily Bible reading across Psalms, Proverbs, and multiple Old and New Testament books.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v25** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Cache-first service worker (`bible-word-v25-cache`) for manual, user-approved updates |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v25 |

---

## What's New in v25

* **Verses Tab Layout & In-Tile Live Typing:** Removed the middle preview bar completely and moved the collapsible **`🛠 Tools`** bar back underneath the Letter Wheel so the wheel sits right below the verse board without ever being pushed down. Typed letters and green/red spell-check repair highlights appear live directly inside the active word's tiles on the board.
* **Multi-Book `📖 Tracker` & Instant `−` / `+` Steppers:**
  * Moved static **Psalms** (`1–150`) and **Proverbs** (`1–31`) to the top of the Tracker.
  * Added **`+ Add Book`** and **`🗑 Remove`** buttons for both **Old Testament** and **New Testament** so you can track multiple OT or NT books simultaneously.
  * Fixed **`−` / `+`** steppers so they respond immediately right after typing a chapter number directly into the box.
* **Manual-Only App Updates:** Switched `sw.js` to **cache-first** and removed automatic background update checks. From v25 onward, Bible Word stays on your installed version until you tap **Check for Updates** in **⚙️ Settings → App Updates**, which displays a compact **`✨ Update available: vXX`** banner with **Update** and **Dismiss** buttons.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v25.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your phone or iPad to load v25. From v25 onward, future updates will wait until you tap **⚙️ Settings → App Updates → Check for Updates** and choose **Update**.
