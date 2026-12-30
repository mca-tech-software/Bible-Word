# Bible Word (v27)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture, master all 66 books of the Bible, and track your daily Bible reading across Psalms, Proverbs, and multiple Old and New Testament books.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v27** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Cache-first service worker (`bible-word-v27-cache`) for manual, user-approved updates |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v27 |

---

## What's New in v27

* **Fixed Old Testament Book Selection & Chapter Persistence (`📖 Tracker`):** Fixed a stale-reference bug where rendering the New Testament rows recreated the Old Testament list in memory, causing Old Testament book changes and typed chapters to snap back to **Genesis 1**. `ensureTrackerState()` now sanitizes lists in-place and every book selector, chapter box, and remove button updates the live state directly.
* **Safe Multi-Book State Cloning & Backup Compatibility:** Deep-clones Tracker lists on load and Backup & Restore so older v23/v24 backups migrate cleanly without sharing references with default state or resetting saved books.
* **Live Scroll-Arrow Updates:** Automatically refreshes the bottom-right floating scroll arrows whenever books are added to or removed from the Tracker.
* **Manual-Only Cache-First Updates:** Preserves cache-first offline loading (`bible-word-v27-cache`) so updates wait until you tap **Check for Updates** in **⚙️ Settings → App Updates** and choose **Update** in the top banner.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v27.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your phone or iPad, go to **⚙️ Settings → App Updates → Check for Updates**, and tap **Update** in the top banner.
