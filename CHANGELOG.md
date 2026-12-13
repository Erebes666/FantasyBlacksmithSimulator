# Changelog

All notable changes to this project will be documented in this file.

---

## [1.4.0] - 2026-12-13

### Changed
- **Gold is now capped at 2,000,000,000** (was 2,147,483,647). This leaves room below the 32-bit integer limit, so gold earned in the game shouldn't make the total overflow. The error message explains why there's a cap.

---

## [1.3.0] - 2026-12-13

### Added
- **Download a backup copy** button. It saves the exact original file as `<name>.save.backup`, which the game won't treat as a save slot, and ticks the backup confirmation.
- **File name warning.** It explains that browsers rename downloads to `Solo1 (1).save` when the name is already taken, and that the file must be renamed back before use. The message shown after downloading repeats this reminder.

### Changed
- The save path now shows `YourUsername` instead of `yourusername`.

---

## [1.2.0] - 2026-12-12

### Added
- **"Where's my save?"** section with the default save folder path.
- Copy button for the `%USERPROFILE%\AppData\LocalLow\CozyPlay\Fantasy Blacksmith Simulator\Saves` path, which File Explorer completes with your username. If the browser blocks copying, the path is selected instead and the button says "Press Ctrl+C".
- Note that AppData is a hidden folder.

---

## [1.1.0] - 2026-12-11

### Added
- **Coin purse design**: leather and gold fantasy theme.
- Drag-and-drop for loading save files.
- Separate error messages for: empty file, not a save file, cut-off or broken compressed data, file damaged by being opened as text, unreadable save data, missing gold entry, and more than one gold store.
- **Heads up** warnings for a save format version other than the tested one, and for uncompressed saves.
- Required **"I've backed up my original save"** checkbox before downloading.
- Shows the change before saving (for example `180 → 5,000`).
- Check before downloading: the gold must read back as the new value, nothing else in the file may have changed, and the compressed output must match exactly after decompressing it again.
- Gold field checks: whole numbers only, from 0 to 2,147,483,647. Accepts thousands separators (`5,000`, `5.000`, `5 000`).
- Message after a successful download, with next steps.

### Fixed
- A cut-off file was wrongly reported as "opened as text".
- Decimal input such as `12.5` was read as `125`.

---

## [1.0.0] - 2026-12-10

### Initial release
- Load a gzip-compressed `.save` file.
- Find gold by following the warehouse's `GoldEntityRef` to the matching `Entities.Amounts` entry.
- Edit gold and download the patched save.
- Only the gold digits are changed. The original formatting and gzip header bytes are kept.
- 100% client-side: no data ever leaves your computer.
