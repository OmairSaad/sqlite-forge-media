# Changelog

## 0.6.1
- **Every tool is free.** Schema and data compare, snapshots, charts, the test data generator, Excel / JSON Lines / batch export, bulk edit and the index advisor no longer show as locked "Premium" tools. No license, account or internet connection is needed for anything.
- Removed the Premium labels, badges, status bar item, Account view and license commands.

## 0.6.0

### New and free
- **Relationship diagram** (Diagram tab): every table with its columns and foreign keys. Drag boxes (positions are remembered), pan, zoom, find a table, auto-arrange, double-click to open, export as SVG.
- **Database info and health**: file and page usage, unused space, journal mode, encoding, largest tables; integrity check, foreign-key check (lists orphaned rows), VACUUM, ANALYZE and `user_version`.
- **Undo and redo** for every change to the database (Ctrl+Z / Ctrl+Y, header buttons, commands), until you save.
- **Read-only mode**, enforced by SQLite (`PRAGMA query_only`): lock icon in the header, remembered per file; `sqliteForge.openReadOnly` makes it the default.
- **Query parameters**: `:name`, `@name`, `$name`, `?NNN` and `?` in the SQL tab ask for values when you run, and the values are remembered. Exports of a parameterised query use the same values.
- **Workspace Databases** view in the sidebar: lists the SQLite files of your open folders (checks the file header, skips `node_modules` and similar). New settings `sqliteForge.workspace.*`.
- Settings are now grouped into categories in the Settings editor. Every existing setting keeps its name and default.

### New power tools (free)
- **Schema compare and migration generator**: compare with another database, a snapshot or the saved file; get a migration script that keeps your data, and apply it with undo.
- **Data compare** with an INSERT / UPDATE / DELETE sync script.
- **Snapshots**: named restore points, restore with undo, compare against any snapshot.
- **Result charts**: bar, line, area, scatter and pie, with hover values and SVG / PNG export.
- **Test data generator**: realistic rows that respect types, NOT NULL, UNIQUE and foreign keys; seeded and previewed.
- **Advanced export**: Excel (.xlsx), JSON Lines, and all tables at once.
- **Bulk edit**: set a value, find and replace, or apply a SQL expression to selected or filtered rows.
- **Index advisor**: suggests indexes for a query and proves each one against the real query plan.

### Improvements and fixes
- Row counts are computed once per change instead of several times (faster edits on large databases).
- The file watcher only runs while a database is open.
- The webview's Content Security Policy nonce now comes from a cryptographic random source.
- Fixed: the Diagram tab, the health dialog, the read-only lock and Ctrl+Z called code that didn't exist in the unreleased 0.6 work.
- Fixed: the read-only button could show the text "null".


## 0.5.3
- One meaning per place: the header's **Revert / Save** are for the whole file and appear only when the file has unsaved changes. Row edits use **Cancel / Update** everywhere (cell editor and Details panel).
- New **Add row** form: no more checkboxes. Each field says what an empty value means (automatic id, column default, or NULL), required fields are checked inline, NULL can be chosen explicitly where a default exists, and the new row is selected and highlighted after adding.
- Fixed: editing a row right after changing its primary key (or rowid) failed with "Row not found". Edits are now written one at a time, in order, and follow the row's new key.
- Fixed: after a reload (key change, sort, added rows) the selected row and checked rows could jump to a different row. They now stay on the same rows.
- Fixed: in narrow editors a pinned primary-key column could cover the whole grid, and the Details panel took too much room. Both now adapt to the panel width, also when the editor is resized.
- Fixed: the status bar overflowed in very narrow editors; the "Unsaved changes" label no longer disappears at medium widths.
- Fixed: the Details panel footer text was cut off ("1 field chang…").
- Dialogs, toasts and editors no longer fade in, so they can never stay invisible if animations are paused.
- New Marketplace page: rewritten feature overview, filter syntax, full keyboard shortcut list and every setting (including `sqliteForge.autoReload`).

## 0.5.2
- Redesigned cell editor: a card over the cell with the column name and type, a wider text box that wraps long values, and Update / Cancel buttons showing their shortcuts (Enter / Esc).
- The editor shows when the value has changed, warns when text is typed into a number column, and has quick buttons for Set to NULL and Open in a larger editor.
- The caret starts at the end of the value (Ctrl+A selects everything) instead of the whole value being highlighted.
- The editor stays inside the grid near its right and bottom edges.
- Fixed: double-clicking a word inside the editor reopened it.

## 0.5.1
- Row details panel: edited fields are highlighted and an **Update row** / **Discard** bar appears; all changed fields are written together in one transaction. Moving to another row applies pending edits instead of dropping them.
- Cell editor shows **Update** and **Cancel** buttons.
- **Save changes** appears as soon as you edit, and applies any pending field edits before saving. Ctrl+S while a field is being edited now applies it and saves.
- Fixed: typing quickly (type, Enter, type…) lost keystrokes or wrote a value into the wrong row.
- Fixed: a background refresh could wipe out a cell you were typing in; it now waits until you finish.
- Fixed: edits made after re-sorting or reloading could target the wrong row; edits now follow the row's key.
- Fixed: after changing an `INTEGER PRIMARY KEY` value, later edits to that row failed with "Row not found".
- Fixed: in narrow editors the header pushed Save and the menu out of view.

## 0.5.0
- Live reload: when another program writes to the database, the open editor updates automatically within about two seconds. No need to close and reopen.
- WAL support: changes your app keeps in `<file>-wal` (SQLite write-ahead log) are now read and shown.
- If you have unsaved edits when the file changes, a banner lets you reload or keep your edits instead of losing them.
- Saving a WAL-mode database keeps it in WAL mode and safely merges the log, with a warning to close the other app first.
- New command and menu item: Reload from disk. New setting: `sqliteForge.autoReload`.

## 0.4.0
- Cleaner, calmer interface: one header with the table name, row count and Data / Structure / SQL tabs.
- Toolbars trimmed to the essentials (Search, Filter, Columns, Details, Add row); everything else lives in a single ⋯ menu.
- Save and Revert appear in the header only when there are unsaved changes.
- Grid uses the VS Code UI font with aligned numbers, taller rows, higher-contrast text and quieter colours.
- Columns stretch to fill the panel, in the data grid and in SQL results.
- Selecting rows swaps the toolbar for a selection bar (Copy, Duplicate, Delete).

## 0.3.0
- Row inspector: a side panel listing every field of the current row vertically, with inline editing, field search and previous/next row (Ctrl+I).
- Pinned columns: the primary key is pinned on wide tables; pin any column from its header menu.
- Columns popover to search, show and hide columns; hidden-column count in the toolbar and status bar.
- Fit columns to the panel, compact or comfortable row density, and narrower default column widths with full values on hover.
- Column header menu: sort, pin, hide, fit width, filter, copy values.
- Type-coloured stripe on every column header and inspector field.
- Fixed: column headers did not stay at the top when scrolling down.
- Column widths, pins and hidden columns are remembered per table.

## 0.2.0
- Redesigned interface built on VS Code theme colours and codicons; works in light, dark and high-contrast themes.
- Fixed: columns were squeezed to a few pixels on wide tables; the grid now keeps real column widths and scrolls sideways.
- Fixed: moving through cells with the keyboard could scroll the header and tabs out of view.
- Typed column headers (key, number, text, JSON, date, binary), NULL and BLOB chips, row-number gutter that turns into a checkbox.
- Filter row is now toggled from the toolbar with a count of active filters; status bar with row range, columns and load time.
- Toolbars collapse to icons in narrow panels; autocomplete ranks tables first after FROM/JOIN.

## 0.1.0
- Initial release: custom editor with data grid, structure editor and SQL workbench; schema explorer; CSV/JSON/SQL import & export.
