# Bible Word (v21)

**Bible Word** is an offline-capable Progressive Web App (PWA) for Android and iPad designed to help you memorize Scripture and master all 66 books of the Bible through interactive word puzzles, word-search maps, single-rotation **◔ Memory** drills, book scrambles, and voice-checked flashcards.

---

## Included Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete single-file web application (HTML, CSS, and JavaScript) for **Bible Word v21** |
| `manifest.json` | Web App Manifest for installing Bible Word to Android and iPad Home Screens |
| `sw.js` | Network-first service worker (`bible-word-v21-cache`) with offline caching and `?vcheck=` live update bypass |
| `icon-192.png` | Standard 192×192 app icon |
| `icon-512.png` | High-resolution 512×512 app icon |
| `icon-maskable-512.png` | Android adaptive maskable 512×512 app icon (safe-zone padded) |
| `apple-touch-icon.png` | iPad / iOS 180×180 Home Screen icon |
| `README.md` | Documentation, feature overview, and deployment guide for v21 |

---

## What's New in v21

* **Top Banner Version Badge:** Displays **`v21`** right next to **📖 Bible Word** in the top header bar, auto-synced with every future update.
* **Portrait Phone Auto-Fit Layout:** Height-aware Letter Wheel sizing, compact vertical spacing, balanced board height, and automatic active-word scrolling keep the verse letters, tools, and full Letter Wheel visible together on portrait phone screens—while leaving iPad and landscape layouts untouched.
* **Verses Tab Tools Repositioned:** Moved the collapsible **`🛠 Tools`** bar between the verse letters/preview bar and the **Letter Wheel**.
* **Chooser-First `Cards` Tab & Exclusive Modes:** Opening **Cards** starts with your verse category selector at the top and stacked **`🎤 Voice`** and **`🃏 Flashcard`** buttons underneath—hiding both panels until you choose one, and displaying only the chosen mode. Tapping **`🃏 Study Verse`** in **Library** lands on the Cards chooser pre-selected to that exact verse and category.
* **Voice Recitation Header & Verse-Only Compare:** Displays the active verse's **Category** and **Bible Reference** at the top of the Voice panel, keeps the dictation box strictly for the **verse text**, and grades **only the verse text** with clean hyphen/dash matching—plus its own **`◀ Prev / ⭐ Mastered / 🔀 Shuffle / Next ▶`** navigation row.
* **Flashcards Default to Full Verse:** Opening **Flashcard** mode defaults to **`Flip Hint: Full`** so the entire verse is shown right away, hiding the **`+1 Word` / `+10 Words` / `Show All`** step buttons unless you switch to **`1st Word`** or **`First 10`**.

---

## Deploying to GitHub Pages

1. Unzip `Bible-Word-v21.zip`.
2. Open your **Bible Word** GitHub repository on the `main` branch.
3. Click **Add file → Upload files**, select all 8 extracted files (`index.html`, `manifest.json`, `sw.js`, `README.md`, and all 4 `.png` icons), and click **Commit changes**.
4. Wait 1–2 minutes for the **Actions** tab to finish deploying GitHub Pages.
5. Open Bible Word on your Android phone or iPad and tap **Update** in the top banner (or run **⚙️ Settings → App Updates → Check for Updates**).

### Data & Syncing
All verses, categories, progress, and settings are saved automatically to each device's local browser storage (`bible_word_v1`). App updates do not erase your data. To copy your library between your Android phone and iPad, use **⚙️ Settings → Backup & Restore → Export .json File** on one device and **Import File** on the other.
