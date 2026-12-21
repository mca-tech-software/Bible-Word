# Bible Word (v17)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture and master all 66 books of the Bible through interactive word puzzles, word-search maps, rotating Sweep & Memory Spin drills, book scrambles, and voice-checked flashcards.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v17** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v17-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v17 |

---

## Features Overview

### Verses Tab (Full Reference Visible + Periodic Letter Color Variations)
* **Full Reference Shown First:** The complete Bible reference (book, chapter, and verse) is displayed immediately at the top of the verse box so you always know which passage you are solving, jumping straight into the first word of the verse.
* **Periodic Letter Color Variations:** Letter tiles, preview chips, and Letter Wheel buttons smoothly rotate through 7 high-contrast color palettes (Theme Default, Ocean Breeze, Sunset Coral, Emerald Garden, Royal Berry, Warm Amber, and Northern Lights) on each new verse and every 3 solved words.
* **Celebrations & Sound Effects:** 5 rotating musical word-solve chimes plus an animated **Fireworks** display and **"Ta-Da!"** fanfare on verse completions and 100% Cards Voice matches.
* **Collapsible Workspace & Gentle Enlargement:** Collapse the Verses top controls, the **🛠 Tools** bar beneath the wheel, and the evenly spaced 4-tab bottom bar to gently enlarge both the verse box and Letter Wheel.
* **Play Modes:** Group dropdown with **◀ Prev / Next ▶**, **Letter Wheel** (**Word Focus** / **Phrase**), **Word Search Map**, **🌀 Memory Spin**, and **◔ Sweep** (rotating solid disk with **Narrow / Medium / Wide** pie cutout sizes).

### Books, Library, Cards & Settings
* **Books Tab (All 66 Books):** **Word Search Map** and **Books Scramble** across Old Testament (39), New Testament (27), All 66 Books, or any combination of canonical divisions.
* **Library Tab:** Collapsible **➕ Add Verse** panel (**Fetch Live** with 66-book autocomplete or **Paste Custom** with optional **Summary / Hint**) above compact expandable verse pills.
* **Cards Tab:** Hidden-reference flip with adaptive **🎤 Voice** dictation & **✅ Compare** for both verse text and spoken Bible references (with cursor-aware insertion, auto-pause on edits, and duplicate filtering).
* **Top-Right `⚙️` Settings:** Houses **App Updates**, collapsible **🏆 Achievements & Badges**, **🎨 Themes & Atmosphere**, **🎵 Audio & Soundscapes**, Gameplay/Sweep options, and **💾 Backup & Restore**.

---

## What's New in v17
* Displayed the full Bible reference immediately at the top of the **Verses** puzzle tile so you can see which verse you are working on right away, starting the wheel directly on the first verse word.
* Added 7 rotating, high-contrast letter color palettes that smoothly shift on each new verse and every 3 solved words across the board tiles, preview chips, and Letter Wheel buttons.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v17.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your Android phone or iPad and tap **Update** in the top banner (or run **⚙️ Settings → App Updates → Check for Updates**).

### Data & Syncing
All verses, categories, progress, and settings are saved automatically to each device's local browser storage (`bible_word_v1`). App updates do not erase your data. To copy your library between your Android phone and iPad, use **⚙️ Settings → Backup & Restore → Export .json File** on one device and **Import File** on the other.
