---
last_updated: 2026-12-16
version: 7.0.1
product_versions:
  windows: "1.1.0"
  ios: "1.3.0"
  android: "1.3.0"
generated_from: "dev-docs/specs/USER_MANUAL_SPEC.instructions.md"
---

# User Manual

## Overview

TextCSV edits CSV and TSV documents as plain text in a local document library.
It is for anyone who needs to view or change delimited text files without a
full spreadsheet program. It supports import, cell editing, row and column
operations, saving, export, and recovery of unsaved edits.

This manual covers the Windows desktop app, which is on the Microsoft Store.
TextCSV is also on Google Play for Android and on the App Store for iPhone;
this manual covers only their Appearance setting so far.
<!-- Verified from: store release status from the TextCSV session, 2026-12-16; platform/windows/text_csv/application/documents.py; platform/windows/text_csv/ui/gui/app.py -->

## Installation and Setup

### Install the app

Install TextCSV from the Microsoft Store. Microsoft Store downloads update
automatically.
<!-- Verified from: store release status from the TextCSV session, 2026-12-16; platform/windows/scripts/msix/build_msix.ps1 -->

## Starting the Program

### Launch and close the app

When TextCSV starts, the window opens with the status **Opening library…**,
then shows **Create a document or import a CSV/TSV file.** A file named on the
command line is imported as a library copy. Without arguments, an interactive
terminal offers **1. Desktop GUI (--gui)** or **q. Quit**. A launch without a
terminal, such as from a shortcut, must include `--gui` or a file.

To quit, close the window or choose **File > Exit**. Pending edits are saved
first; if the save fails, the window stays open.
<!-- Verified from: platform/windows/text_csv/ui/cli/app.py; platform/windows/text_csv/ui/gui/app.py [run]; platform/windows/text_csv/ui/gui/views/window.py; platform/windows/text_csv/ui/gui/events/editor.py [close] -->

## Getting Around

### Navigate the interface

- The left sidebar lists each document with its size and last-opened time. Type
  in **Filter documents** to narrow the list. Double-click a document, or select
  it and press **Enter**, to open it.
- The right side is the grid. Drag column boundaries to change widths and drag
  the divider to resize the sidebar.
- The window title shows the document name and size. A leading `*` means the
  document has unsaved changes.
- The **File**, **Edit**, **Grid**, and **Help** menus hold all commands. The
  toolbar repeats **New**, **Import**, **Save**, **Export CSV**, **Add row**,
  and **Add column**. Right-click a cell for grid commands.
- The status bar at the bottom reports save and recovery results.
- **Help > Privacy** explains local storage and shows the library location.
- **Help > Keyboard Shortcuts** lists every keyboard shortcut, read from the
  menus.
<!-- Verified from: platform/windows/text_csv/ui/gui/views/window.py; platform/windows/text_csv/ui/gui/app.py [build_window]; platform/windows/text_csv/ui/gui/events/library.py [refresh]; platform/windows/text_csv/ui/gui/events/editor.py [title] -->

## Everyday Tasks

### Create and edit a document

1. Choose **New**.
1. Enter a document name and confirm. An empty name becomes **Untitled**.
1. A blank three-by-three grid opens.
1. Enter text in a cell: double-click the cell, or select it and start typing.
1. Choose **Save** to save edits in the app library.

Cells contain text. Leading zeroes and numeric-looking values stay as typed;
there are no formulas or automatic number conversions.
<!-- Verified from: platform/windows/text_csv/ui/gui/events/library.py [create]; platform/windows/text_csv/adapters/library.py [create]; platform/windows/text_csv/domains/document/codec.py [normalize] -->

### Change rows and columns

Use **Add row** or **Add column** to append. To insert above, below, before, or
after the selected cell, or to delete its row or column, right-click the cell
or use the **Grid** menu.

At least one row and one column always remain. Deleting a row or column takes
effect immediately.
<!-- Verified from: platform/windows/text_csv/ui/gui/app.py [build_window]; platform/windows/text_csv/ui/gui/events/grid.py; platform/windows/text_csv/domains/document/models.py -->

### Use editing tools

1. Select a rectangle of cells and press **Ctrl+C** to copy it as tab-separated
   text.
1. Select the destination cell and press **Ctrl+V** to paste CSV or TSV text.
   The grid grows when needed.
1. Press **Delete** to clear the selected cells without removing rows or
   columns.
1. Choose **Edit > Edit multiline cell** or press **Ctrl+Enter** to edit a cell
   that contains line breaks.
1. Choose **File > Rename** or press **F2** to rename the current document, then
   save.

Changes have no undo history. **File > Reload saved copy** discards all edits
since the last save after you confirm.
<!-- Verified from: platform/windows/text_csv/ui/gui/events/grid.py; platform/windows/text_csv/ui/gui/events/library.py [rename]; platform/windows/text_csv/ui/gui/events/editor.py [reload] -->

### Remove a document

Select the document in the sidebar, choose **File > Delete document**, and
confirm.

The library copy and its recovery draft are removed. Original imported files and
exported copies are not affected.
<!-- Verified from: platform/windows/text_csv/ui/gui/events/library.py [remove]; platform/windows/text_csv/application/documents.py [remove] -->

### Recover unsaved edits

Reopening a document restores a readable recovery draft, and the status shows
**Recovered unsaved edits**. Save or export the recovered edits.

If the saved library copy changed elsewhere, the status reports that the saved
copy changed. Export your edits first, then choose **File > Reload saved copy**
and confirm to discard them. The app does not overwrite a conflicting saved
copy.

A recovery draft is written about half a second after a cell edit is committed.
If the app is forced to close before then, the latest change can be lost.
**File > Export recovery draft** works even when the library cannot open, and
**File > Retry opening library** tries to open it again.
<!-- Verified from: platform/windows/text_csv/application/documents.py [open_document]; platform/windows/text_csv/ui/gui/events/editor.py [checkpoint, reload]; platform/windows/text_csv/ui/gui/events/recovery.py -->

## Settings and Preferences

To open Settings, choose **File > Settings**, or press Ctrl and the comma key
(Ctrl+,).

| Setting | What it does | Values | Default |
| --- | --- | --- | --- |
| Appearance | Sets the app's colors | System, Light, or Dark | System, which follows Windows |

TextCSV saves your choice in `settings.json` in its data folder and applies it
at once and at every start. Settings also has **Send Feedback** and **About
TextCSV**. Sidebar and column widths can be adjusted while the app is open;
they reset when it restarts.
<!-- Verified from: platform/windows/text_csv/ui/gui/settings_dialog.py; platform/windows/text_csv/config/settings.py; platform/windows/text_csv/ui/gui/appearance.py; platform/windows/text_csv/ui/gui/app.py -->

### Appearance on iPhone and Android

In the iPhone and Android apps, open **Settings** and choose **Appearance**:
System, Light, or Dark. System, the default, follows your phone's setting. The
app saves your choice and applies it at once and at every start.
<!-- Verified from: platform/ios/text_csv/Support/SettingsView.swift; platform/ios/text_csv/Support/Appearance.swift; platform/android/app/src/main/res/values/strings.xml [appearance] -->

## Importing and Exporting

### Import a document

1. Choose **Import**.
1. Select a CSV, TSV, or plain text file.
1. Edit the new library copy. Importing the same file again creates another
   copy. The original file is never changed.

TextCSV works out the separator, a comma, tab, semicolon, or pipe, by
counting separators outside quotes in the first five records. It also works out
the encoding: UTF-8, UTF-16 with or without a byte order mark, or Windows-1252.
Quoted separators, escaped quotes, and line breaks inside quoted cells are
supported. Shorter rows are padded with empty cells. No column names are
required. If TextCSV guesses wrong, use
[Import with options](#import-with-options). For example:

```csv
Name,Notes
Example,"Text with a comma, preserved"
```
<!-- Verified from: platform/windows/text_csv/domains/document/codec.py; platform/windows/text_csv/adapters/files.py [read_import]; platform/windows/text_csv/application/documents.py [import_file] -->

### Import with options

Use Import with Options when TextCSV reads a file with the wrong separator or
the wrong characters.

1. Choose **File > Import with Options**, or press Ctrl+Shift+I.
1. Select a CSV, TSV, or plain text file.
1. In **Separator**, choose Comma, Tab, Semicolon, or Pipe. **Automatic** shows
   the separator TextCSV found.
1. In **Text encoding**, choose UTF-8, UTF-16, or Western (Windows-1252).
   **Automatic** shows the encoding TextCSV found.
1. Check the preview, which shows the first five rows and six columns as your
   choices read them.
1. Choose **Import**. The new copy opens in the editor.

Your choices apply to this import only. To read the file another way later,
import it again. If an encoding can't read the file, TextCSV says so in place
of the preview and turns off **Import**, and nothing is added to your library.
The original file is never changed.
<!-- Verified from: platform/windows/text_csv/ui/gui/import_options.py; platform/windows/text_csv/application/imports.py; platform/windows/text_csv/adapters/files.py [decode_chosen]; platform/windows/text_csv/ui/gui/app.py -->

### Export a CSV copy

1. Choose **Export CSV**.
1. Select a destination and filename. Confirm replacement if asked about an
   existing file.
1. Wait for the export result. Canceling leaves the document unchanged.

Exports use UTF-8, commas between fields, and CRLF line endings. An export
includes current edits but does not save them in the app library; choose
**Save** separately. The status shows **CSV exported. Library save state is
unchanged.**
<!-- Verified from: platform/windows/text_csv/domains/document/codec.py [serialize]; platform/windows/text_csv/adapters/files.py; platform/windows/text_csv/ui/gui/events/library.py [export] -->

## Commands and Shortcuts

### Keyboard shortcuts

| Shortcut | Menu command | What it does |
| --- | --- | --- |
| Ctrl+N | File > New | Create a document |
| Ctrl+O | File > Import | Import a file |
| Ctrl+Shift+I | File > Import with Options | Import a file with a chosen separator and encoding |
| Ctrl+, | File > Settings | Open Settings |
| Ctrl+S | File > Save | Save in the app library |
| Ctrl+Shift+S | File > Export CSV | Export a CSV copy |
| F2 | File > Rename | Rename the current document |
| Alt+F4 | File > Exit | Close, saving pending edits first |
| Ctrl+C | Edit > Copy | Copy selected cells |
| Ctrl+V | Edit > Paste | Paste CSV or TSV text |
| Delete | Edit > Clear cells | Clear selected cells |
| Ctrl+Enter | Edit > Edit multiline cell | Edit a cell with line breaks |
| Ctrl+/ | Help > Keyboard Shortcuts | List every keyboard shortcut |

The remaining menu commands have no shortcuts. **Help > Keyboard Shortcuts**
also lists the grid's own keys, such as Tab, Enter, and Esc.
<!-- Verified from: platform/windows/text_csv/ui/gui/app.py [build_window] -->

### Terminal options

TextCSV accepts these command-line options.

| Command or option | Accepted values | What it does |
| --- | --- | --- |
| `FILE` | Path to a CSV or TSV file | Import the file and open the desktop app |
| `--gui` | None | Open the desktop app without the startup menu |
| `-h`, `--help` | None | Show usage and exit |

There is no separate command-line editing mode.
<!-- Verified from: platform/windows/text_csv/ui/cli/app.py; platform/windows/text_csv/main.py; platform/windows/pyproject.toml [project.scripts] -->

## Your Data Files

| Data | Files and locations |
| --- | --- |
| Library, recovery drafts, and settings | `library.sqlite3`, `recovery/*.json`, and `settings.json` in the `data` folder under `%LOCALAPPDATA%/text-csv/`; a portable build keeps them under a `text-csv-data` folder beside the program. **Help > Privacy** shows the location. |
| Imported originals and exported files | They stay where you chose. |

Do not edit library or recovery files by hand. Export a CSV to get an editable
copy. TextCSV does not send documents over the network.
<!-- Verified from: platform/windows/text_csv/config/path_handler.py [resolve_storage, DATA_DIR]; platform/windows/text_csv/main.py; platform/windows/text_csv/application/documents.py; platform/windows/text_csv/ui/gui/app.py [Privacy] -->

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| Library cannot open | Storage is unavailable, full, or not permitted | Make space or fix permissions, then choose **File > Retry opening library**. Export readable recovery drafts if needed. |
| **Could not complete operation** after Save or Export | The save or file operation failed | Keep the document open, fix storage access, and retry Save, or export your edits. |
| Status says the saved copy changed | The library copy changed after you opened it | Export your edits, then reload the saved copy. |
| Cells are not split into columns, or characters look wrong, after Import | TextCSV guessed the separator or encoding wrong, or the file uses one it doesn't read | Choose **File > Import with Options** and pick the separator and text encoding. If none fits, save the file as UTF-8 CSV from the program that made it, and import again. |
| **Recovery unavailable** in the status | Recovery drafts cannot be written | Keep the document open until Save or Export succeeds. |
<!-- Verified from: platform/windows/text_csv/ui/gui/events/editor.py [run]; platform/windows/text_csv/adapters/files.py [read_import]; platform/windows/text_csv/application/documents.py; platform/windows/text_csv/ui/gui/import_options.py -->

## FAQ

**Does Save change the file I imported?** No. Save updates the library copy.
Export writes a new file where you choose.
<!-- Verified from: platform/windows/text_csv/application/documents.py -->

**Does exporting save my changes?** No. Choose **Save** separately.
<!-- Verified from: platform/windows/text_csv/ui/gui/events/library.py [export] -->

**Can I undo a change?** No. TextCSV has no undo history. **File > Reload
saved copy** discards all edits since the last save.
<!-- Verified from: platform/windows/text_csv/ui/gui/app.py; platform/windows/text_csv/ui/gui/events/editor.py [reload] -->

## Feedback

Send bug reports and feature requests by email to
<feedback@plaintxtoffice.com> or through the feedback form at
<https://plaintxtoffice.com/feedback/>.

In the app, choose **Send Feedback...** on the toolbar, **Help > Send
Feedback...**, or **Send Feedback** in the About window. **Report a Bug** and
**Request a Feature** open a draft in your email app with your app version and
Windows version filled in, and **Use the Web Form** opens the feedback form in
your browser. Your documents are never included, and nothing is sent until you
send it.
<!-- Verified from: platform/windows/text_csv/ui/gui/app.py; platform/windows/text_csv/ui/gui/feedback.py [add_feedback_action, _INTRO] -->

## About TextCSV

Choose **Help > About TextCSV** to see the app icon, name, and version, with
links to the TextCSV website, Privacy Policy, Terms of Service, and this User
Manual on GitHub, and a **Send Feedback** button.
<!-- Verified from: platform/windows/text_csv/ui/gui/views/about.py [AboutDialog, ABOUT_LINKS] -->

## Glossary

- **Library:** the app's collection of saved documents.
- **Recovery draft:** a local copy of unsaved edits, kept separately from the
  saved document.
- **CSV / TSV:** plain text tables with values separated by commas or tabs.
- **Saved-copy conflict:** the library copy changed after the editor opened it.
