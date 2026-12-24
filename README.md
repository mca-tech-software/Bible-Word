# Bible Word (v20)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture and master all 66 books of the Bible through interactive word puzzles, word-search maps, single-rotation **◔ Memory** drills, book scrambles, and voice-checked flashcards.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v20** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v20-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v20 |

---

## What's New in v20

* **Long-Word Spell-Check Repair Mode (6+ Letters):** Configure how many wrong letters are allowed in **⚙️ Settings → Gameplay, Clues & Memory Mode → Long-Word Spell Check** (*Off / 1–4 / Any*; default *Up to 2*). When a 6+ letter word is misspelled within your limit, correct letters lock in **green**, misspelled letters turn **red**, and the active red slot **slowly blinks** so tapping on the wheel fixes each wrong letter in order (**`💡 Hint`** fixes the blinking slot; **`⌫ Back`** clears the word).
* **Floating Bottom-Right `▲` / `▼` Scroll Arrows:** Automatically appear on long scrollable lists (such as **Library** topics) to smoothly jump to the top or bottom, shifting cleanly with the swipeable bottom menu.
* **Realistic Atmosphere Animations & Winter Contrast:** Replaced plain dots/shapes with 6-pointed rotating crystalline snowflakes (paired with a deeper wintry slate-blue **Winter Snowfall** backdrop and crisp flakes on **Christmas Cheer**), veined **Autumn Leaves**, teardrop **Spring Rain** with subtle water ripples, and winged glowing **Summer Fireflies**.
* **Upgraded Acoustic Sound Engine:** Replaced basic oscillators with soft wooden-key letter taps, 5 layered acoustic word chimes (harp roll, wooden marimba, crystal wind chime, warm kalimba, celesta bell), richer chord-swell **Ta-Da!** fanfare with soft room reverb, muted woodblock error thud, and stereo **Droplet Rain**, **Bubbling Brook**, **Soft Classical Piano**, and **Gentle Harp** soundscapes.
* **Collapsible Settings Tiles:** **🔄 App Updates** stays open at the top of **⚙️ Settings**, while the remaining 7 sections start collapsed as clean tappable tiles.
* **Simplified `Cards → 🎤 Voice` Comparator:** Unified flow with a clear default prompt reminding you to recite the **Bible reference first, followed by the full verse(s)**—grading reference + verse together without mode-switching or false red flags, plus clean hyphen/dash matching.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v20.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your Android phone or iPad and tap **Update** in the top banner (or run **⚙️ Settings → App Updates → Check for Updates**).

### Data & Syncing
All verses, categories, progress, and settings are saved automatically to each device's local browser storage (`bible_word_v1`). App updates do not erase your data. To copy your library between your Android phone and iPad, use **⚙️ Settings → Backup & Restore → Export .json File** on one device and **Import File** on the other.
