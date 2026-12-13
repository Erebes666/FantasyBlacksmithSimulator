# Coin Purse Gold Editor

A small editor for changing your gold in **Fantasy Blacksmith Simulator** saves. It runs in your browser.

It's a single HTML file. There's nothing to install, no server is involved, and your save never leaves your computer.

---

## Features

- Edit your **gold**
- Click to choose your save file, or drag it onto the page
- "Where's my save?" section with the default folder path and a copy button
- **Download a backup copy** of your original save before editing
- Shows the change before you save, for example `180 → 5,000`
- Checks the save file and stops with a clear message if anything looks wrong (see [Safety checks](#safety-checks))
- The download button stays locked until you confirm you've backed up your save
- Checks the edited file before downloading it: the gold must have the new value, and nothing else may have changed

---

## How to use

1. **Close the game.**

2. **Find your save file.** By default it's in:
   ```
   C:\Users\YourUsername\AppData\LocalLow\CozyPlay\Fantasy Blacksmith Simulator\Saves
   ```
   Quickest way there: paste this into the File Explorer address bar and press Enter. It fills in your username for you:
   ```
   %USERPROFILE%\AppData\LocalLow\CozyPlay\Fantasy Blacksmith Simulator\Saves
   ```
   > AppData is a hidden folder. You won't see it while browsing unless hidden items are shown, but pasting the path works either way.

3. **Open `coin-purse-gold-editor.html`** in your browser.

4. **Load your save file** (for example `Solo1.save`) by clicking **Open your save file…** or dragging the file onto the page.

5. **Back up your save.** Click **Download a backup copy**, or copy the file somewhere safe yourself. The backup is named `Solo1.save.backup`. Because it doesn't end in `.save`, the game won't mistake it for a save slot. To restore it, remove `.backup` from the name.

6. **Enter the new gold amount.** Whole numbers only. `5000`, `5,000`, `5.000` and `5 000` all work.

7. Tick **I've backed up my original save**, then click **Fill the purse**.

8. **Check the file name** in your Downloads folder. If a file with the same name was already there, your browser may have named the new one `Solo1 (1).save`. Rename it to exactly `Solo1.save`.

9. **Replace** the original file in the Saves folder with the downloaded one, then start the game.

---

## Safety checks

When you load a file, the editor stops without changing anything and tells you why if the file:

| Problem | Message |
|---|---|
| Is empty | The file is empty. |
| Isn't a save file | This doesn't look like a game save. |
| Is compressed but cut off or broken | The save file is damaged: the compressed data is broken or cut off. |
| Was opened or copied as text, which corrupts it | The save file is damaged: it was opened or copied as text. |
| Contains unreadable save data | The save data is unreadable. |
| Has no gold entry | Couldn't find the gold in this save. |
| Has more than one possible gold entry | Found more than one gold store (the editor won't guess). |

It opens the save but shows a **Heads up** warning if:
- the save uses a format version other than the one it was tested on (`StateVersion` 1), or
- the save isn't compressed. In that case it's saved back uncompressed, the same as it came in.

The gold field rejects empty values, negative numbers, decimals, letters, and anything above **2,000,000,000**.

That cap is deliberately below the 32-bit integer limit (2,147,483,647). It leaves about 147 million gold of room, so earning more in the game shouldn't make the gold overflow to a negative number. How the game handles very large amounts hasn't been tested.

Your original file is never modified. The editor only downloads new files.

---

## Compatibility

| Browser | Status |
|---|---|
| Chrome | Tested |
| Edge | Tested |
| Firefox | Tested |

It needs a browser that supports `CompressionStream` / `DecompressionStream`. Older browsers show a "Your browser is too old" message instead of failing silently.

---

## Technical notes

- A save file is **gzip-compressed JSON**, with Windows (CRLF) line endings and 2-space indentation.
- Gold isn't stored as a single top-level value. The editor finds it by following a reference:
  1. `Warehouse.Warehouses.<id>.GoldEntityRef` gives `{ "Id": 2, "ConfigId": 4 }` (in the tested save).
  2. `Entities.Amounts` contains the entry whose `OwnerRef` matches that reference.
  3. That entry's `Amount` field is the gold.
- The edit only replaces the digits of the gold amount in the original text. Everything else stays exactly as it was: formatting, key order and number formats.
- The file is compressed again with the browser's gzip, and the original gzip header bytes (timestamp and OS byte) are copied back in.
- Before downloading, the editor decompresses its own output and checks that it matches the edited text exactly.

| Field | Location | Type |
|---|---|---|
| Gold | `Entities.Amounts[*].Amount`, where `OwnerRef` equals the warehouse's `GoldEntityRef` | Integer |

---

## Disclaimer

This tool is for personal, single-player use only. Use it at your own risk, and always keep a backup of your original save. This project isn't affiliated with or endorsed by CozyPlay or the developers of Fantasy Blacksmith Simulator.
