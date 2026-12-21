# Bible Word (v14)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture and master all 66 books of the Bible through interactive word puzzles, word-search maps, rotating Sweep & Memory Spin drills, book scrambles, and voice-checked flashcards.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v14** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v14-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v14 |

---

## Features Overview

### Streamlined Navigation
* **4-Tab Bottom Bar:** **🎯 Verses**, **🗺️ Books**, **📚 Library**, and **🃏 Cards**.
* **Top-Right `⚙️` Settings:** Tap the gear icon in the top-right header to open **Settings** (including **App Updates**, collapsible **🏆 Achievements & Badges**, **🎨 Themes & Atmosphere**, **🎵 Audio & Soundscapes**, Gameplay/Sweep options, and **💾 Backup & Restore**). Tap `⚙️` again—or any bottom tab—to return right to your study tab.

### Verses Tab
* **Group Dropdown & Prev/Next Bar:** Choose **All** or any verse category from a compact dropdown at the top of the tab and step forward or backward through that group with **◀ Prev** and **Next ▶**.
* **Letter Wheel & Word Search Map:** Practice in **Word Focus** or **Phrase** mode, or switch to the interactive **Word Search Map** with **Easy / Medium / Hard**, **In Order / Free Find**, and **Hide Words** masking.
* **🌀 Memory Spin & ◔ Sweep:** Use the glowing spotlight or the solid rotating disk with a pie-slice cutout (**Narrow / Medium / Wide** in Settings) that reveals each **whole word** intact as it sweeps past.

### Books Tab (All 66 Books)
* **Word Search Map & Books Scramble:** Study Old Testament (39), New Testament (27), All 66 Books, or any combination of canonical divisions (including the unified **Minor Prophets 28–39**) in **One-by-One** or **Build & Check** scramble modes.

### Library Tab (With Built-In `➕ Add Verse`)
* **Collapsible `➕ Add Verse` Panel:** Tap **➕ Add Verse** right at the top of **Library** to **Fetch Live** (with 66-book autocomplete) or **Paste Custom** from any translation, complete with category tags and optional **Summary / Hint**.
* **Compact Expandable Verse Pills:** Filter by category or search by reference, text, translation, or hint. Tap any pill to expand with **▶ Play**, **🃏 Study Verse**, **✏️ Edit**, and **🗑 Delete**.

### Cards Tab (Hidden-Reference Flip + Voice Reference & Verse Check)
* **Hidden Reference on Verse Side:** Flipping a card—or switching **🔁 Ref ↔ Verse**—shows only the verse text so the Bible reference stays hidden until you flip back.
* **Adaptive `🎤 Voice` & `✅ Compare` Tile:**
  * **Reference side showing:** Dictate the **verse text** from memory and check it word-by-word.
  * **Verse side showing:** Automatically switches to **🎤 Voice Reference** so you can dictate the **Bible reference** from memory. Spoken forms like *"First / Second / Third"*, *"chapter / verse / through"*, spoken numbers, and *"Psalm / Psalms"* are normalized automatically.
  * Includes cursor-aware insertion, auto-pause on manual edits, and Android duplicate-phrase filtering.

---

## What's New in v14
* Streamlined the bottom navigation bar to **4 tabs** (**Verses**, **Books**, **Library**, **Cards**).
* Moved **⚙️ Settings** to the top-right header and removed the top-bar speaker (`🔊`) and palette (`🎨`) buttons (Audio and Themes remain in Settings).
* Moved **➕ Add Verse** into a collapsible panel at the top of the **📚 Library** tab.
* Moved **🏆 Achievements & Badges** into a collapsible card inside **⚙️ Settings** with a live earned count (`earned / total`).
* Removed the Bible reference from the verse-text side of flashcards so it stays hidden when flipped.
* Upgraded **Cards → 🎤 Voice & ✅ Compare** to automatically switch into **Voice Reference** mode when viewing the verse side, with natural spoken-reference matching.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v14.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your Android phone or iPad and tap **Update** in the top banner (or run **⚙️ Settings → App Updates → Check for Updates**).

### Data & Syncing
All verses, categories, progress, and settings are saved automatically to each device's local browser storage (`bible_word_v1`). App updates do not erase your data. To copy your library between your Android phone and iPad, use **⚙️ Settings → Backup & Restore → Export .json File** on one device and **Import File** on the other.
