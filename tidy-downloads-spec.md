# Downloads auto-organizer — spec

A Tauri desktop app for macOS that watches a folder (e.g. Downloads), detects new files, and helps sort them into category subfolders. Runs as both a menu bar utility and a normal window, with a toggle to start/stop watching, and an ask-first confirmation flow before any file is moved.

## 1. Goal

Stop Downloads (or any watched folder) from becoming a junk drawer, without silently moving files around — every move is a decision you approve.

## 2. Tech stack

- **Rust** — app logic, file system watching, file operations
- **Tauri** — window/tray shell, packages everything into a native `.app`
- **React** - UI for the window
- **Crates**:
  - `notify` — cross-platform file system watcher
  - `serde` + `serde_json` — for the pending-items list and (later) config
  - Tauri's built-in notification and tray APIs

## 3. Core concepts

### 3.1 Watch toggle

- Global state: `is_watching: bool`, shared via `Arc<Mutex<bool>>` (or a Tauri-managed state struct)
- Controlled from both the tray menu and the window
- When off, no `notify` watcher is running — not just ignoring events, the watcher itself isn't created
- When toggled on, spawn the watcher on the currently configured folder
- When toggled off, drop/stop the watcher cleanly

### 3.2 Categories (v1, hardcoded)

| Category   | Extensions                           |
| ---------- | ------------------------------------ |
| Images     | png, jpg, jpeg, heic, gif, webp, svg |
| Documents  | pdf, doc, docx, pages, txt, md       |
| Archives   | zip, rar, 7z, tar, gz                |
| Installers | dmg, pkg                             |
| Other      | anything not matched above           |

(v2: user-editable rules — see Future work.)

### 3.3 File lifecycle / state machine

Each detected file moves through these states:

1. **Detected** — `notify` fires a create/rename event
2. **Settling** — wait briefly (debounce) to avoid acting on temp files (e.g. browser `.crdownload` before rename to final name)
3. **Pending** — file is stable, category has been matched, added to the in-memory pending list, shown in the window + optionally a system notification
4. **Resolved** — user clicks either:
   - **Move** → `fs::rename` into the category subfolder, log entry added as "moved"
   - **Skip** → no file operation, log entry added as "skipped"

### 3.4 Settling / debounce logic

- On file create/rename event, start a short timer (e.g. 1–2 seconds)
- If no further events for that path occur before the timer fires, treat it as settled and move to Pending
- If another event fires (e.g. rename from `.crdownload` to `.pdf`), reset the timer using the new path
- This avoids reacting to partial downloads or temp files

## 4. UI surfaces

### 4.1 Tray (menu bar) icon

Right-click menu:

- Start watching / Stop watching (single toggle item, label changes based on state)
- Open window
- Quit

### 4.2 Main window

- **Header**: current watched folder path, watch toggle switch (mirrors tray state)
- **Pending section**: list of files awaiting a decision, each row shows:
  - filename
  - detected category
  - Move button / Skip button
- **Activity log**: reverse-chronological list of past decisions ("moved `report.pdf` → Documents", "skipped `installer.dmg`")
- Closing the window hides it (does not quit the app) — app stays alive via the tray icon

## 5. Data flow (Rust ↔ frontend)

- Rust maintains the pending list and log as app state
- Tauri **events** push updates to the frontend when:
  - a new file enters Pending state (`file-pending` event)
  - a decision is resolved (`file-resolved` event, updates log)
- Frontend calls Tauri **commands** for user actions:
  - `toggle_watching()`
  - `resolve_file(path, decision)` where decision is `"move"` or `"skip"`
  - `get_state()` — used on window open/reopen to sync current pending + log without waiting for events

## 6. Build order (recommended)

1. Scaffold blank Tauri app (`cargo create-tauri-app`), confirm a window opens
2. Build tray icon + menu (Start/Stop/Open/Quit), wire to a shared toggle boolean — test this before any file watching exists
3. Get `notify` working standalone (plain Rust binary, console output only) watching a test folder
4. Integrate: toggle on → start watcher → print detected file paths to console
5. Add debounce/settling logic before treating a file as Pending
6. Add extension → category matching (`match` statement)
7. Build window UI: pending list with Move/Skip buttons, activity log
8. Wire buttons to `resolve_file` command → real `fs::rename` on Move, log-only on Skip
9. Add system notifications for new Pending items
10. Polish: empty states, error handling (e.g. move fails because destination folder doesn't exist yet — create it if missing)

## 7. Key risks / tricky parts

- **Temp file churn**: downloads often appear as `.crdownload` / `.download` / `.part` before final rename — debounce logic must handle this, and temp extensions should probably be ignored entirely rather than categorized
- **Race conditions**: a file could be deleted or moved by another process between detection and the user clicking Move — handle `fs::rename` errors gracefully (log "already gone" rather than crashing)
- **Permissions**: macOS may prompt for folder access permissions (especially for Downloads) — handle the case where the watch fails to start due to permissions, surface this in the UI rather than failing silently
- **Duplicate filenames**: if `Documents/report.pdf` already exists, decide: overwrite, rename to `report (1).pdf`, or block the move and flag it in the log

## 8. Out of scope for v1 (future work)

- User-editable category rules (config file, likely JSON or TOML via `serde`)
- Undo last move
- Duplicate-download detection (e.g. `report(1).pdf` vs `report.pdf`)
- "Not opened in 30 days" archival suggestions
- Multiple watched folders at once
- Launch-at-login option
- Stats dashboard ("340 files sorted this month")

## 9. Definition of done (v1 MVP)

- [ ] App launches with tray icon and window
- [ ] Toggle starts/stops watching the Downloads folder
- [ ] New files are detected and correctly categorized by extension
- [ ] Temp/partial download files are not prematurely categorized
- [ ] Pending files appear in the window with Move/Skip actions
- [ ] Move actually relocates the file to the correct subfolder (creating it if missing)
- [ ] Skip leaves the file untouched
- [ ] Activity log reflects all resolved decisions
- [ ] Closing the window doesn't quit the app; Quit from the tray does
