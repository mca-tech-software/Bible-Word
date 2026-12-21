# Bible Word (v19)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture and master all 66 books of the Bible through interactive word puzzles, word-search maps, single-rotation **◔ Memory** drills, book scrambles, and voice-checked flashcards.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v19** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v19-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v19 |

---

## Features Overview

### Verses Tab & `◔ Memory` Mode
* **Single-Rotation `◔ Memory` Drill:** Opening **◔ Memory** (from either Letter Wheel tools or Word Search Map) runs **one full 360° rotation** revealing each whole word inside the pie cutout, then stops automatically. Tap **`⏸ Pause` / `▶ Resume`** mid-pass or **`▶ Continue`** once stopped to run another full rotation.
* **Refined Pie Cutout Sizes:** Choose **Narrow (32°)**, **Medium (52°)**, or **Wide (84°)** in **⚙️ Settings → Memory Pie Cutout Size**, along with **Memory Speed** presets and slider.
* **Blanked Single-Character Tiles:** Single-letter words (like *I* or *a*) and single-digit numbers stay blank on the Letter Wheel even when 1st-letter hints are enabled, so you choose the letter yourself.
* **Continue-Swiping on the Letter Wheel:** Lift your finger mid-word for double or repeated letters (e.g., `D-E-F` → `E-N-S-E`) and keep swiping seamlessly from your existing letters.
* **Full Reference Shown First & Per-Verse Color Palettes:** The complete Bible reference appears immediately at the top of the verse box, and letter colors stay consistent throughout each verse before shifting to the next of 7 palettes on the next verse.
* **Celebrations & Sound Effects:** 5 rotating musical word-solve chimes plus an animated **Fireworks** display and **"Ta-Da!"** fanfare on verse completions and 100% Cards Voice matches.

### Collapsible Workspace & Swipeable Bottom Menu
* **Swipe-Up / Swipe-Down Bottom Menu:** Swipe down anywhere on the evenly spaced 4-tab bottom bar (**Verses**, **Books**, **Library**, **Cards**) to hide it; swipe up on the slim grabber pill above your device's bottom home bar to bring it back (tap fallback supported).
* **Collapsible Top Controls Everywhere:** Slim one-line toggle strips hide or show top controls on **Verses**, **Books**, and **Cards**—plus the **🛠 Tools** bar beneath the Letter Wheel—gently enlarging the verse box, Letter Wheel, or flashcard into the freed space. On **Cards**, **🎤 Voice** stays accessible right on the slim top strip.

### Books, Library, Cards & Settings
* **Books Tab (All 66 Books):** Collapsible setup bar above **Word Search Map** and **Books Scramble** across Old Testament (39), New Testament (27), All 66 Books, or any combination of canonical divisions.
* **Library Tab:** Collapsible **➕ Add Verse** panel (**Fetch Live** with 66-book autocomplete or **Paste Custom** with optional **Summary / Hint**) above compact expandable verse pills.
* **Cards Tab:** Collapsible deck/hint controls with taller flashcard space, hidden-reference flip, and adaptive **🎤 Voice** dictation & **✅ Compare** (green matched, amber missed, red extra/wrong words) for both verse text and spoken Bible references.
* **Top-Right `⚙️` Settings:** Houses **App Updates**, collapsible **🏆 Achievements & Badges**, **🎨 Themes & Atmosphere**, **🎵 Audio & Soundscapes**, Gameplay & Memory options, and **💾 Backup & Restore**.

---

## What's New in v19
* Removed **Memory Spin** and renamed **Sweep** to **`◔ Memory`** across Letter Wheel tools, Word Search Map, modal header, and Settings.
* Updated **`◔ Memory`** to perform **one full 360° rotation** and stop automatically, switching the action button to **`▶ Continue`** whenever you want another pass (with **`⏸ Pause` / `▶ Resume`** mid-pass).
* Shifted the **`◔ Memory`** pie cutout sizes so the previous Narrow is now Medium: **Narrow (32°)**, **Medium (52°)**, and **Wide (84°)**.
* Updated the Letter Wheel 1st-letter hint logic so single-letter words and single-digit numbers stay blank instead of being auto-revealed.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v19.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your Android phone or iPad and tap **Update** in the top banner (or run **⚙️ Settings → App Updates → Check for Updates**).

### Data & Syncing
All verses, categories, progress, and settings are saved automatically to each device's local browser storage (`bible_word_v1`). App updates do not erase your data. To copy your library between your Android phone and iPad, use **⚙️ Settings → Backup & Restore → Export .json File** on one device and **Import File** on the other.
