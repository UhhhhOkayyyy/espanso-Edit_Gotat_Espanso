# Edit Gõ tắt Espanso — project notes

Single-file web page (`index.html`, identical copy `Edit_Gotat_Espanso.html`) for editing the Espanso text-expansion file `Go_Tat_by_Canh.yml` (OneDrive…/Espanso/match). Runs in Chrome/Edge (File System Access API), hosted on GitHub Pages. UI text is Vietnamese.

## Structure
- `index.html` = HTML + CSS + embedded js-yaml (one very long line in the middle — don't read/edit it) + main script at the end of the file.
- After editing `index.html`, always copy it to `Edit_Gotat_Espanso.html` so both stay identical.
- Default favicon = Espanso app icon, base64 in `<link id="fav">`.

## Current features
- NO autosave. Save with 💾 Lưu button or Ctrl+S. Adding a new row (💾 on a blank row) and deleting write the file immediately.
- Always 2 blank rows at the top of the table for quick add; refilled to 2 after saving. Ctrl+Enter = save the blank row.
- No .yml.bak backup.
- Pin 📌 (unlimited), stored in localStorage `gotat-pins:<file name>` keyed by trigger; pinned rows shown first.
- Delete needs 2 clicks (first click shows "❓" with red border, 3 s).
- Sound after every finished action (Web Audio, `ding()`).
- Themes: Backlit Amber, Backlit Violet, Backlit Jade, Backlit Ice (from Vikey; glow via `--glow`, moved to the top once via localStorage flag `gotat-th-backlit`), Dim, Dracula, Luxury, Business, Silk, Classic, Indigo, Neon, Glass, Sky, Dark, Night — reorder / pin / delete (2 clicks) / restore.
- Favicon changeable via 🖼️ (paste image URL), ↺ resets.
- Page max width 950px. Layout: sticky top `<header>` holds the Home title `h1` (left, 30% width, ellipsis) and the search box `#q` (fills the rest, flush right). Buttons (guide, theme, open, save, favicon), `#favbar` and the info row (folder path + file name + count) live in a fixed bottom bar `<footer id="bar">` (placed before the scripts). `setHH()` sets `--hh` (header height, sticky table head) and `--fh` (bottom bar height → body padding). Theme menu opens upward, scrolls if tall.
- Action column: each row's buttons sit in `.acts`, a 4-column grid (word 84px · Shift 84px · pin 44px · delete 44px); the blank rows' 💾 Lưu uses `.span2`, so all buttons line up vertically.
- Auto-reopens last file (handle in IndexedDB), lazy-loads 20 rows on scroll.
- Per-row `word` toggle button (🔤 true / 🔤 false), also on the 2 blank rows (default true; user set `undo_backspace: false` in Espanso config, so the legend only explains when expansion fires). Toggling marks the row dirty (saved with 💾/Ctrl+S); writes explicit `word: true|false`. Legend for true/false is on the right of the "Nội dung thay thế" header.
- Per-row Shift toggle (🔠 true / 🔠 false) = Espanso `propagate_case` (ko → không, Ko → Không, KO → KHÔNG), also on the 2 blank rows (default true). On file open, matches without `propagate_case` get `true` (counted in `pcAdded`, `changed = true`, listed in `pending()`; written on 💾 Lưu without reordering). Explicit `false` is kept. Rows with an uppercase letter in the trigger show a warning badge (`upWarn`). Legend for 🔠 true/false sits under the 🔤 legend. `snap()` includes `p`.
- Quick filter bar `.flt` (rendered by `fltHtml()` above the table): Tất cả · 🔤 false · 🔠 false · ⚠️ có chữ hoa, each with a count; state `flt` ('' | w | p | u), rules in `FLT`, combined with the search in `render()`; `goHome()` resets it. Warning badge has a ⬇️ abc button (`data-act="lower"`) that lowercases that trigger (`lower(r)`, marks dirty, saved with 💾); with filter `u` a bulk button (`lowerAll`) lowercases every listed row.
- Unsaved-changes guard: each row keeps `o = snap(m)` (trigger, replace, word) from the file; `pending()` lists the diffs + typed blank rows. F5/Ctrl+R/Cmd+R opens the custom `<dialog id="leave">` listing changes (Save & reload / Discard (2 clicks) / Stay). Closing the tab or the browser's reload button can only show the browser's native prompt; if the user stays, the custom dialog opens afterwards.
- Home: clicking the `h1` title (top bar) or browser Back clears the search and scrolls to top (`goHome()`; typing a search pushes one history state `{s:1}`).
- Back is blocked from leaving the page: a guard history state `{g:1}` is pushed on first pointerdown/keydown; popstate to a null state re-pushes it and shows "⛔ Đã chặn Back…". Mouse back button (mouseup button 3), Alt+Left, Cmd+[ are intercepted by `backPressed()`.
- On save, rows just added/edited (dirty, sorted by `r.at` desc) move to the top of the file and list.
- After every successful `save(extra)`, a 5 s toast `#toast` in the screen center lists what was saved (`pending(false)` + extra lines such as deletes); click to close.

## Rules when editing
- Every delete/discard action needs confirmation (2 clicks or confirm button).
- Every finished + saved action must play a sound.
- Before pushing: `node --check` the main script and test with Playwright (mock `showOpenFilePicker`).
