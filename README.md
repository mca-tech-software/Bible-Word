# Bible Word (v18)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture and master all 66 books of the Bible through interactive word puzzles, word-search maps, rotating Sweep & Memory Spin drills, book scrambles, and voice-checked flashcards.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v18** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v18-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v18 |

---

## Features Overview

### Collapsible Workspace & Swipeable Bottom Menu
* **Swipe-Up / Swipe-Down Bottom Menu:** Swipe down anywhere on the evenly spaced 4-tab bottom bar (**Verses**, **Books**, **Library**, **Cards**) to hide it; swipe up on the slim grabber pill above your device's bottom home bar to bring it back (tap fallback also supported).
* **Collapsible Top Controls Everywhere:** Slim one-line toggle strips let you tuck away the top controls on **Verses**, **Books**, and **Cards**—plus the **🛠 Tools** bar beneath the Letter Wheel—and automatically expand the puzzle box, Letter Wheel, or flashcard into the freed space.
* **Voice Always Accessible on Cards:** Even when the **Cards** top controls are collapsed, the **🎤 Voice** button stays right on the slim top strip for instant dictation.

### Verses Tab
* **Continue-Swiping on the Letter Wheel:** Lift your finger mid-word for double or repeated letters (e.g., `D-E-F` → `E-N-S-E`) and keep swiping seamlessly from your existing letters without having to tap the rest one by one.
* **Full Reference Shown First:** The complete Bible reference is revealed immediately at the top of the verse box so you always know which verse you are solving.
* **Per-Verse Letter Color Palettes:** Letter tiles, preview chips, and Letter Wheel buttons stay on one consistent color palette for the entire verse and smoothly shift to the next of 7 palettes when you move to a different verse.
* **Celebrations & Sound Effects:** 5 rotating musical word-solve chimes plus an animated **Fireworks** display and **"Ta-Da!"** fanfare on verse completions and 100% Cards Voice matches.
* **Play Modes:** Group dropdown with **◀ Prev / Next ▶**, **Letter Wheel** (**Word Focus** / **Phrase**), **Word Search Map**, **🌀 Memory Spin**, and **◔ Sweep** (**Narrow / Medium / Wide** pie cutout sizes).

### Books, Library, Cards & Settings
* **Books Tab (All 66 Books):** Collapsible top setup bar above **Word Search Map** and **Books Scramble** across Old Testament (39), New Testament (27), All 66 Books, or any combination of canonical divisions.
* **Library Tab:** Collapsible **➕ Add Verse** panel (**Fetch Live** with 66-book autocomplete or **Paste Custom** with optional **Summary / Hint**) above compact expandable verse pills.
* **Cards Tab:** Collapsible deck/hint controls with taller flashcard space, hidden-reference flip, and adaptive **🎤 Voice** dictation & **✅ Compare** (green matched, amber missed, red extra/wrong words) for both verse text and spoken Bible references.
* **Top-Right `⚙️` Settings:** Houses **App Updates**, collapsible **🏆 Achievements & Badges**, **🎨 Themes & Atmosphere**, **🎵 Audio & Soundscapes**, Gameplay/Sweep options, and **💾 Backup & Restore**.

---

## What's New in v18
* Added **Swipe-Up / Swipe-Down** gesture support for the bottom navigation bar (with a slim grabber pill and tap fallback).
* Added collapsible top controls to **Books** (above **Your Order** / **Word Search Map**) and **Cards** (above the flashcard, expanding the card height while keeping **🎤 Voice** always visible on the top strip).
* Enabled **Continue-Swiping** on the Letter Wheel so lifting your finger mid-word for double or repeated letters lets you resume swiping right from your existing letters.
* Locked the **Verses** letter color palette so colors stay consistent throughout each verse and only shift when you move to a different verse.
* Kept **Cards → Voice Compare** clean with its original green/amber/red color-coded word comparison.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v18.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your Android phone or iPad and tap **Update** in the top banner (or run **⚙️ Settings → App Updates → Check for Updates**).

### Data & Syncing
All verses, categories, progress, and settings are saved automatically to each device's local browser storage (`bible_word_v1`). App updates do not erase your data. To copy your library between your Android phone and iPad, use **⚙️ Settings → Backup & Restore → Export .json File** on one device and **Import File** on the other.
