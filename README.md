# Bible Word (v12)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture and master all 66 books of the Bible through interactive word puzzles, word-search maps, book scrambles, and flashcards.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v12** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v12-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v12 |

---

## Features Overview

### Verses Tab
* **Group Dropdown & Prev/Next Bar:** Choose **All** or any verse category (e.g., *Peace*, *Strength*, *Survival Verses*) from a compact dropdown at the top of the tab, and step forward or backward through that group with **◀ Prev** and **Next ▶**.
* **Letter Wheel Mode:** Solve verses in **Word Focus** or **Phrase** mode with adjustable wheel sizing, decoy letter controls, 10-word verse chunking for longer passages, hints, peek, and **Memory Spin**.
* **Word Search Map Mode:** Practice the active verse as an interactive word-search grid with **Easy / Medium / Hard** difficulties, **In Order / Free Find** modes, **Hide Words** memory masking, hints, and drag or tap-start/tap-end selection.

### Books Tab (All 66 Books)
* **Word Search Map:** Switch between **Old Testament (39)** and **New Testament (27)**, tap one or more division pills (including the unified **Minor Prophets 28–39**) to combine them into a single map, choose **Easy / Medium / Hard**, and open **View All OT / NT** anytime without affecting your active game.
* **Books Scramble:** Scramble the **Old Testament (39)**, **New Testament (27)**, **All 66 Books**, or any combination of canonical divisions. Reassemble them in **One-by-One** mode or **Build & Check** mode with swap support, undo, hints, and mistake tracking.

### Add & Library Tabs
* **Fetch Live & Paste Custom:** Look up verses via open translations with 66-book autocomplete or paste from any translation (`NKJV`, `ESV`, `NLT`, `NASB`, `NIV`, `CSB`, `AMP`, or custom).
* **Optional Summary / Hint:** Attach a brief summary or memory hint to any verse when adding or editing.
* **Compact Expandable Verse Pills:** Filter by category or search by reference, text, translation, or hint. Verses display as compact pills showing the reference and a one-line preview; tap any pill to expand the full verse with **▶ Play**, **🃏 Study Verse**, **✏️ Edit**, and **🗑 Delete**.

### Cards, Badges & Settings
* **Cards Tab:** Scrollable category flashcard decks with hidden-word summary pills, configurable reveal modes, and subtle summary/hint display. Tapping **🃏 Study Verse** from the Library jumps straight to that exact verse's card.
* **Badges & Atmosphere:** Track points, stars, 66-book mastery, and unlockable badges alongside seasonal themes, weather animations, and soothing nature or instrumental soundscapes.
* **App Updates & Backup/Restore:** Automatic GitHub version check on launch and via the **App Updates** tile at the top of **Settings**, displaying an **Update / Dismiss** banner whenever a newer version is live. Export/import `.json` backups anytime to sync verses and settings between Android and iPad.

---

## What's New in v12
* Added a **Verses** tab group dropdown menu with **◀ Prev / Next ▶** buttons and position indicator.
* Reorganized the **Library** tab into compact, touch-to-open verse pills with optional **Summary / Hint** previews.
* Renamed **Study Deck** to **Study Verse** to jump directly to that verse's flashcard.
* Moved **App Updates** into its own card at the top of **Settings** with explicit **Update** and **Dismiss** buttons in the top banner.
* Removed the redundant **Offline & App Status** diagnostic card from Settings while keeping offline caching, persistent storage, and the top-bar **Install** pill active.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v12.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your Android phone or iPad and tap **Update** in the top banner (or run **Settings → App Updates → Check for Updates**).

### Installing as a Home Screen App
* **Android (Chrome):** Open your `github.io` link and tap the **⬇ Install** button in the top bar (or **⋮ → Install app**).
* **iPad (Safari):** Open your `github.io` link, tap the **Share** button, and choose **Add to Home Screen**.

### Data & Syncing
All verses, categories, progress, and settings are saved automatically to each device's local browser storage (`bible_word_v1`). App updates do not erase your data. To copy your library between your Android phone and iPad, use **Settings → Backup & Restore → Export .json File** on one device and **Import File** on the other.
