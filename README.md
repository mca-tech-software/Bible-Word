# Bible Word (v15)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture and master all 66 books of the Bible through interactive word puzzles, word-search maps, rotating Sweep & Memory Spin drills, book scrambles, and voice-checked flashcards.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v15** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v15-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v15 |

---

## Features Overview

### Streamlined & Collapsible Workspace
* **Evenly Spaced & Collapsible 4-Tab Bottom Bar:** **🎯 Verses**, **🗺️ Books**, **📚 Library**, and **🃏 Cards** are evenly spaced across the full width of the bar, with a centered **▾ / ▴ Menu** handle to tuck the bar out of the way whenever you want extra screen space.
* **Collapsible Verses Controls & Wheel Tools:** Collapse the controls above the verse box (mode switcher, group dropdown, Prev/Next, and play options) and/or the **🛠 Tools** bar underneath the Letter Wheel with one tap.
* **Adaptive Gentle Enlargement:** As you collapse the top controls, wheel tools, and bottom shortcut bar, both the **verse box** and the **Letter Wheel** gently expand into the freed space—and your collapsed/expanded preferences are saved automatically.
* **Top-Right `⚙️` Settings:** Tap the gear icon in the top-right header to open **Settings** (including **App Updates**, collapsible **🏆 Achievements & Badges**, **🎨 Themes & Atmosphere**, **🎵 Audio & Soundscapes**, Gameplay/Sweep options, and **💾 Backup & Restore**).

### Verses Tab
* **Group Dropdown & Prev/Next Bar:** Choose **All** or any verse category from a compact dropdown and step forward or backward with **◀ Prev** and **Next ▶**.
* **Letter Wheel & Word Search Map:** Practice in **Word Focus** or **Phrase** mode, or switch to the interactive **Word Search Map** with **Easy / Medium / Hard**, **In Order / Free Find**, and **Hide Words** masking.
* **🌀 Memory Spin & ◔ Sweep:** Use the glowing spotlight or the solid rotating disk with a pie-slice cutout (**Narrow / Medium / Wide** in Settings) that reveals each **whole word** intact as it sweeps past.

### Books Tab (All 66 Books)
* **Word Search Map & Books Scramble:** Study Old Testament (39), New Testament (27), All 66 Books, or any combination of canonical divisions (including the unified **Minor Prophets 28–39**) in **One-by-One** or **Build & Check** scramble modes.

### Library Tab (With Built-In `➕ Add Verse`)
* **Collapsible `➕ Add Verse` Panel:** Tap **➕ Add Verse** right at the top of **Library** to **Fetch Live** (with 66-book autocomplete) or **Paste Custom** from any translation, complete with category tags and optional **Summary / Hint**.
* **Compact Expandable Verse Pills:** Filter by category or search by reference, text, translation, or hint. Tap any pill to expand with **▶ Play**, **🃏 Study Verse**, **✏️ Edit**, and **🗑 Delete**.

### Cards Tab (Hidden-Reference Flip + Voice Reference & Verse Check)
* **Hidden Reference on Verse Side:** Flipping a card—or switching **🔁 Ref ↔ Verse**—shows only the verse text so the Bible reference stays hidden until you flip back.
* **Adaptive `🎤 Voice` & `✅ Compare` Tile:** Dictate the **verse text** when viewing the reference side, or automatically switch to **🎤 Voice Reference** when viewing the verse side (normalizing spoken ordinals, numbers, *"chapter / verse / through"*, and *"Psalm / Psalms"*).

---

## What's New in v15
* Added a slim one-tap toggle bar above the **Verses** puzzle box to collapse the mode switcher, group dropdown, Prev/Next bar, and mode options.
* Placed the 7 Letter Wheel action buttons inside a collapsible **🛠 Tools** bar underneath the wheel.
* Fixed the 4-tab bottom shortcut bar to space **Verses**, **Books**, **Library**, and **Cards** evenly across the full width, and added a centered **▾ / ▴ Menu** handle to collapse it.
* Added adaptive gentle enlargement so both the **verse box** and the **Letter Wheel** smoothly grow larger as you collapse those bars, saving your preferences automatically.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v15.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your Android phone or iPad and tap **Update** in the top banner (or run **⚙️ Settings → App Updates → Check for Updates**).

### Data & Syncing
All verses, categories, progress, and settings are saved automatically to each device's local browser storage (`bible_word_v1`). App updates do not erase your data. To copy your library between your Android phone and iPad, use **⚙️ Settings → Backup & Restore → Export .json File** on one device and **Import File** on the other.
