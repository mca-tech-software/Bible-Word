# Bible Word (v26)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture, master all 66 books of the Bible, and track your daily Bible reading across Psalms, Proverbs, and multiple Old and New Testament books.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v26** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Cache-first service worker (`bible-word-v26-cache`) for manual, user-approved updates |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v26 |

---

## What's New in v26

* **Fixed `📖 Tracker` Steppers & Buttons on Startup:** Moved Tracker event wiring into the main startup boot sequence so **Psalms**, **Proverbs**, **Old Testament**, **New Testament**, **`+ Add Book`**, and all **`−` / `+`** steppers respond immediately—both before and right after typing a chapter number.
* **Compact Phone Verse Chunks (6 Words) & Wheel Clearance:** Splits long verses into **6 words per part** on phones (keeping 10 words per part on iPad), caps the top verse board height in portrait mode (`24vh–34vh`), and fits the **Letter Wheel** cleanly above the **`Swipe up for menu`** handle so bottom letters are never covered or pushed off-screen.
* **Manual-Only Cache-First Updates:** Keeps v25's cache-first service worker (`bible-word-v26-cache`) so updates wait until you tap **Check for Updates** in **⚙️ Settings → App Updates** and choose **Update** in the top banner.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v26.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your phone or iPad, go to **⚙️ Settings → App Updates → Check for Updates**, and tap **Update** in the top banner.
