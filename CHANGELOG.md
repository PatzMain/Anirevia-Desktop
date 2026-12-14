# Patch Notes

All updates and improvements for **Anirevia Desktop** are listed below.

---

## [0.1.7] - 2026-12-14

### New Features
- **New KickAssAnime Source (`kaa.lt`):** Added **KickAssAnime** to the server list with independent 1080p HLS streaming, full **SUB** and **DUB** coverage (including newer releases like *Solo Leveling Season 2* and *Overgeared*), and multi-language WebVTT captions.
- **New Direct MegaPlay Source (`megaplay.buzz`):** Added **MegaPlay** with direct MAL-ID resolution across four redundant HLS mirrors, **SUB** and **DUB** support, WebVTT subtitles, and intro/outro skip timestamps — completely independent of Anikoto scraping.

### Bug Fixes & Improvements
- **Fixed Anikoto Playback Fallback:** Updated Anikoto mirror extraction to fall back cleanly to `/stream/getSourcesNew` when legacy `/stream/getSources` endpoints return errors.
- **Fixed Multi-Audio HLS DUB/SUB Selection:** Updated the local HLS manifest proxy to enforce English audio on **DUB** streams and Japanese audio on **SUB** streams when servers flag Japanese as the default audio track.
- **Expanded Subtitle Language Detection:** Added ISO-639-2 three-letter subtitle code support (`spa`, `fre`, `ger`, `por`, `ita`, `ara`, `jpn`) so international caption tracks label accurately.

---

## [0.1.6] - 2026-12-13

### New Features
- **New Anikoto Source (`anikoto.tv`):** Added **Anikoto** to the streaming server list with wide **SUB** and **DUB** coverage across MegaPlay and VidTube mirrors, AES-256-CBC stream decryption, WebVTT subtitles, automatic intro/outro skip timestamps, MAL-ID fallback matching, and disguised HLS segment header sanitization.
- **Subtitle Font Styles:** Pick from **Default** (Manrope), **Anime** (Trebuchet), **Serif** (Georgia), **Mono** (Consolas), **Casual**, and **Small Caps** right inside **CC → Caption Style** or **Settings → Captions**.
- **More Subtitle Sizes & Themes in Settings:** Added extra text sizes (**Tiny 75%**, **Medium 112%**, **Huge 175%**, **Giant 200%**) and extra themes (**Clean Shadow**, **Soft Glass**, **Cyber Cyan**, **Sakura**, and **Light Box**) in **Settings → Captions**, while keeping the in-player CC popup fast and uncluttered.

### Bug Fixes
- **Fixed Live Subtitle Styling:** Replaced native WebView2 `::cue` subtitle rendering with a custom WebVTT/SRT/ASS caption overlay so changing **Font Style**, **Text Size**, and **Theme** now applies immediately on active video subtitles in both windowed and fullscreen playback without restarting the video.

---

## [0.1.5] - 2026-11-28

### New Features
- **Subtitle Text Size:** Choose between **Small (85%)**, **Normal (100%)**, **Large (125%)**, and **Extra Large (150%)** subtitles.
- **Subtitle Themes:** Pick from **Classic** (white text with black outline), **Cinema Box** (white text on a dark backdrop), or **High Contrast** (yellow text with black outline).
- **Live Subtitle Preview:** Preview your text size and theme right inside the video player (**CC → Caption Style**) or in **Settings → Captions**. Changes apply immediately without interrupting playback and are saved automatically.

---

## [0.1.4] - 2026-11-28

### Improvements & Fixes
- **Cleaner Watch Page:** Moved the bookmark button to a simple bookmark icon in the top-right corner of the anime info section.
- **Better Long Title Handling:** Fixed spacing on the watch page and prevented long episode titles from stretching cards in **Continue Watching**, **My Lists**, **Downloads**, **Episodes**, and **Search**.
- **Cleaner Episode Titles:** Fixed broken apostrophes and extra release text that sometimes appeared in episode titles.
- **Refreshed Home Banner:** Updated the Home spotlight badges and slide indicators to a sharper, cleaner look.
- **Simpler Download Folder Setting:** Cleaned up the Download Folder option in Settings into a neat single row with a **Choose Folder** button.

---

## [0.1.3] - 2026-11-28

### New Features
- **My Lists:** Added **My Lists** to the top bar so you can bookmark anime to your Watchlist and browse your Watch History — no account required.
- **Upcoming Episode Countdowns:** Currently airing anime now show a live countdown and local release time for the next episode inside the description area.
- **Choose Download Quality:** You can now pick `Auto`, `1080p`, `720p`, or `480p` right inside the **Download Episodes** window.
- **Easy Folder Picker:** Pick your download folder using the standard Windows folder window instead of typing a folder path.

### Improvements
- Simplified **Settings** by removing unnecessary source options (handled automatically in the background).
- Removed individual download icons from the Episodes list so downloading stays clean and organized in the **Download Episodes** window.

---

## [0.1.2] - 2026-11-28

### New Features
- **Download Episodes Window:** Added a dedicated screen where you can pick single or multiple episodes to download at once (`Current EP`, `Select All`, `Clear`, and `SUB / DUB`).
- **Smarter Automatic Server Selection:** Always chooses the fastest, best-quality server automatically in the background.

### Improvements
- Redesigned the area below the video player with a cleaner layout, full-width anime title, episode button, and simpler `Server 1 (SUB)` / `Server 1 (DUB)` labels.

---

## [0.1.1] - 2026-11-27

### Fixes & Polish
- **Video Player Fix:** Fixed a bug where clicking player controls (like Mute, Volume, or Speed) could accidentally restart the video from the beginning.
- **Seek Icons:** Replaced `-10s` and `+10s` text buttons with clean rewind/forward icons.

---

## [0.1.0] - 2026-11-27

### First Release
- Launched **Anirevia Desktop** for Windows.
- Includes Home spotlight & discovery shelves, Search, custom video player with subtitles and Skip Intro/Outro, Continue Watching, and reliable offline episode downloads.
