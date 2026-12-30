# Bible Word (v24)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture, master all 66 books of the Bible, and track your daily Bible reading across the Old Testament, Psalms, Proverbs, and New Testament.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v24** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v24-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v24 |

---

## What's New in v24

* **New `📖 Tracker` Tab (5th Bottom Tab):** A dedicated two-column **Book of the Bible | Chapter** reading tracker with 4 rows:
  * **Old Testament:** Picker for all **39 Old Testament books** (Genesis–Malachi) with exact chapter counts and `−` / `+` steppers.
  * **Psalms (Fixed):** Locked to **Psalms** (`1–150`) with `−` / `+` steppers.
  * **Proverbs (Fixed):** Locked to **Proverbs** (`1–31`) with `−` / `+` steppers.
  * **New Testament:** Picker for all **27 New Testament books** (Matthew–Revelation) with exact chapter counts and `−` / `+` steppers.
* **Automatic Book & Testament Rollover:** Tapping `+` on the last chapter of an OT or NT book automatically advances to Chapter 1 of the next book (looping **Malachi 4 → Genesis 1**, **Revelation 22 → Matthew 1**, **Psalm 150 → 1**, and **Proverbs 31 → 1**), and `−` steps cleanly backward across book and testament boundaries.
* **Direct Chapter Entry & Backup Sync:** Tap any chapter number to type your starting chapter directly. All 4 reading spots save automatically and are included in **⚙️ Settings → Backup & Restore** `.json` exports and imports.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v24.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your phone or iPad and tap **Update** in the top banner (or run **⚙️ Settings → App Updates → Check for Updates**).
