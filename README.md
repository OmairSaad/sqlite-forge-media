# SQLite Forge

**Open, browse, edit and query SQLite databases without leaving VS Code.**

Click any `.sqlite`, `.sqlite3`, `.db`, `.db3`, `.s3db` or `.sl3` file and it opens in a fast, spreadsheet-style editor with a row details panel, a structure editor, a SQL workbench and a relationship diagram. No native modules and nothing to install separately: it works the same on Windows, macOS, Linux and remote workspaces.

![The SQLite Forge data grid with the row details panel open](images/data-grid.png)

- **Edit like a spreadsheet:** type, press Enter, keep going. Every edit is checked against the column's type and constraints.
- **Safe by default:** changes stay in memory until you **Save**, every change can be undone, and read-only mode locks a file completely.
- **Live reload:** when your app writes to the database (including WAL mode), the editor updates on its own.
- **Private:** your data never leaves your machine. No account, no telemetry.

SQLite Forge is free, and everything above stays free. [**Premium**](#premium) adds professional tools: schema and data compare with generated migrations, snapshots, charts, a test data generator, Excel export, bulk edit and an index advisor.

---

## Free and Premium

| | Free | Premium |
|---|:---:|:---:|
| Open, browse and edit any SQLite file (WAL included), live reload | ✓ | ✓ |
| Spreadsheet grid, row details panel, filters, search, pinned columns | ✓ | ✓ |
| SQL workbench: autocomplete, formatting, EXPLAIN plans, history, saved queries | ✓ | ✓ |
| Query parameters (`:name`, `@name`, `$name`, `?`) | ✓ | ✓ |
| Structure editor and New table designer | ✓ | ✓ |
| Relationship diagram | ✓ | ✓ |
| Database health: integrity and foreign-key checks, VACUUM, ANALYZE | ✓ | ✓ |
| Undo / redo, read-only mode | ✓ | ✓ |
| Import CSV, TSV, JSON; export CSV, JSON, SQL, Markdown and full SQL dumps | ✓ | ✓ |
| Workspace database finder | ✓ | ✓ |
| **Schema compare and migration generator** | | ✓ |
| **Data compare** with sync script | | ✓ |
| **Snapshots** (named restore points) | | ✓ |
| **Result charts** (bar, line, area, scatter, pie; SVG / PNG export) | | ✓ |
| **Test data generator** | | ✓ |
| **Advanced export:** Excel (.xlsx), JSON Lines, all tables at once | | ✓ |
| **Bulk edit** (set, find and replace, SQL expression) | | ✓ |
| **Index advisor** (verified against the query plan) | | ✓ |

Run **SQLite Forge: Free and Premium** from the Command Palette to see your plan and the full comparison.

---

## Edit cells in place

Double-click a cell, press <kbd>Enter</kbd> or <kbd>F2</kbd>, or just start typing. Long values wrap in the editor instead of scrolling off to the side. Click **Update** or press <kbd>Enter</kbd> to apply and move down, press <kbd>Tab</kbd> to move right, or <kbd>Esc</kbd> to cancel.

![Editing a cell: the editor shows the column name and type with Update and Cancel buttons](images/cell-editor.png)

- Values follow the column type: `12` typed into an `INTEGER` column is stored as a number. The editor warns you before text goes into a number column.
- **Set to NULL** with one click or <kbd>Ctrl+Shift+0</kbd>. NOT NULL columns can't be set to NULL by mistake.
- Long text and JSON open in a larger editor with **Format JSON**. BLOBs open in a hex viewer.

## Row details panel

Press <kbd>Ctrl+I</kbd> (or **Details**) to see every field of the selected row. Edited fields are highlighted, and **Update row** writes them all in one transaction: if one value is rejected, none are applied and your edits stay in place so you can fix them.

![The Details panel with two edited fields and the Update row button](images/row-details.png)

## Add rows with a clear form

Every field says what an empty value means: **auto** (the id is assigned for you), **default** (the column default is used), or **required**. Missing required fields are pointed out before anything is written.

![The Add row form with required, automatic and default fields](images/add-row.png)

## Filter, sort and search

Click a header to sort. Open **Filter** for a filter box on every column, or search all columns at once.

| Filter | Matches |
|---|---|
| `abc` | contains "abc" (not case-sensitive) |
| `=42`, `!=x` | equals, not equals |
| `>10`, `<=2024-01-01` | compares numbers or text |
| `10..20` | between 10 and 20 |
| `NULL`, `!NULL` | is empty, is not empty |
| `""` | empty text |

![Orders filtered to delivered orders over 500, sorted by total](images/filters.png)

Also in the grid: pin columns, show or hide columns, resize and fit widths, compact or comfortable rows, select several rows to duplicate or delete them, and copy rows as CSV, TSV (pastes into Excel or Google Sheets), JSON, INSERT statements or Markdown. Right-click a foreign-key value to open the linked row.

## SQL workbench

A SQL editor with syntax highlighting, autocomplete for tables, columns (including `alias.column`), functions and keywords, and one-click formatting.

![The SQL tab running a query, with history on the right](images/sql.png)

- <kbd>Ctrl+Enter</kbd> runs everything (or the selection). <kbd>Ctrl+Shift+Enter</kbd> runs only the statement under the cursor.
- Each statement gets its own result with row count, timing and rows changed. Errors point at the statement that failed.
- **Query parameters:** write `:name`, `@name`, `$name`, `?2` or `?` and SQLite Forge asks for the values when you run the query, and remembers them. Numbers are passed as numbers; put text in single quotes (`'042'`) to keep it as text.
- **EXPLAIN QUERY PLAN** as a tree, with full table scans highlighted.
- Query **history** for each database, **saved queries**, and ready-made snippets.

![The query parameters dialog asking for :country and :since](images/v0.6/query-parameters.png)

## Structure

Columns, types, defaults, keys, indexes, foreign keys, triggers and the `CREATE` statement in one view. Add, rename and drop columns, create unique, partial or descending indexes, and rename, empty or drop tables. The **New table** designer covers primary keys, AUTOINCREMENT, NOT NULL, UNIQUE, DEFAULT, REFERENCES, `WITHOUT ROWID` and `STRICT`, with a live SQL preview.

![The Structure tab for the orders table](images/structure.png)

## Relationship diagram

The **Diagram** tab draws every table with its columns and the foreign keys between them. Drag boxes to arrange them (positions are remembered), pan and zoom (<kbd>Ctrl</kbd>+scroll), find a table, double-click to open it, and export the diagram as SVG.

![The relationship diagram of a shop database](images/v0.6/diagram.png)

## Database info and health

**⋯ → Database info and health** shows file size, page usage, unused space, journal mode, encoding, `user_version` and the largest tables. Run an integrity check, find rows whose foreign keys point at missing parents, and VACUUM or ANALYZE the database.

![The database health dialog after a passing integrity check](images/v0.6/health.png)

## Undo, redo and read-only mode

Every change, whether a cell edit, an imported file, a dropped column or a script you ran, can be undone with <kbd>Ctrl+Z</kbd> and redone with <kbd>Ctrl+Y</kbd>, until you save. Click the lock in the header to make a database **read-only**: SQLite itself then refuses every change, including from the SQL tab. Your choice is remembered per file, and `sqliteForge.openReadOnly` makes read-only the default.

## Saving and live reload

Edits are made in memory and the tab shows as modified. **Save** (<kbd>Ctrl+S</kbd>) writes the file, and **Revert** discards every unsaved change. Hot exit and backups work like any other VS Code file. Prefer writing after every change? Turn on `sqliteForge.autoSave`.

When another program writes to the database (your app, a migration, a CLI), the open editor reloads within about two seconds, including changes still held in the `-wal` file of WAL-mode databases. If you have unsaved edits, a banner asks before anything is replaced.

## Import and export

- Import **CSV, TSV or JSON** into a new table (column types are detected) or into an existing table (headers are matched by name). The whole import runs as one transaction.
- Export a table or query result as CSV, JSON, SQL INSERTs or Markdown, and the **whole database as a SQL dump**.

## Sidebar

The **SQLite Forge** view in the activity bar has three sections:

- **Databases:** open databases with their tables (with row counts), views, indexes, triggers and columns. Right-click for Open, Structure, Select first 100 rows, Copy name, Drop, New query and Export dump.
- **Workspace Databases:** every SQLite file in your open folders, found when you expand the section (files are checked for the SQLite header, so other `.db` files such as `Thumbs.db` are skipped).
- **Account:** your edition, and the license actions.

You can also run the current `.sql` file, or the selected text, against an open database from the editor title bar.

---

## Premium

Premium is for developers who work with SQLite every day. Each tool runs locally, on your machine, and every change it makes is a single undoable step.

### Schema compare and migrations

Compare the open database with another file, another open database, a snapshot, or its own saved version on disk. SQLite Forge lists every added, removed and changed table, column, index, view and trigger, and writes the **migration script**:

- new columns that SQLite can add in place use `ALTER TABLE … ADD COLUMN`;
- every other table change uses the [12-step rebuild](https://sqlite.org/lang_altertable.html#otheralter) SQLite requires, keeping the data of all common columns;
- indexes, views and triggers are dropped and recreated in a safe order, and the script ends with `PRAGMA foreign_key_check`.

Apply it to the open database in one step (undoable, nothing is written until you save), open it in an editor, or copy it.

![Schema compare between a development and a production database](images/v0.6/premium-compare.png)

### Data compare

Row-by-row comparison of every table by primary key (or rowid): added, removed and changed rows with the changed cells highlighted, plus an `INSERT` / `UPDATE` / `DELETE` sync script.

### Snapshots

Save named restore points of a database ("Before migration"), restore them with undo, or compare the current state against any snapshot. Snapshots are stored privately by VS Code, never in your project.

![The Snapshots dialog](images/v0.6/premium-snapshots.png)

### Result charts

Chart any query result as a bar, line, area, scatter or pie chart: pick the X and Y columns and an optional aggregate. Charts follow your VS Code theme, show values on hover, and export as SVG or PNG.

![A line chart of monthly revenue with a hover tooltip](images/v0.6/premium-chart.png)

### Test data generator

Fill a table with realistic rows. Generators are picked from column names and types (names, emails, dates, prices, URLs, UUIDs, coordinates, status values and more) and can be changed per column. NOT NULL and UNIQUE are respected and foreign keys point at rows that exist. The same seed always gives the same rows, and a preview is shown before anything is inserted.

![The test data generator with column generators and a preview](images/v0.6/premium-data-generator.png)

### Bulk edit

Change one column on the selected rows, or on every row that matches the current filters: set a value, find and replace, or apply a SQL expression such as `upper(name)` or `price * 1.1`. A live preview shows how many rows will change, with before and after values.

![Bulk edit with a preview of the rows that will change](images/v0.6/premium-bulk-edit.png)

### Index advisor

Click **Suggest indexes** under a query plan. SQLite Forge finds the tables the query reads in full, proposes indexes on the columns it filters, joins and sorts by, and **proves** each one: the index is created inside a savepoint, the plan is read again, and everything is rolled back. You only see indexes SQLite actually uses, with the plan before and after.

![The index advisor suggesting an index that turns a table scan into an index search](images/v0.6/premium-index-advisor.png)

### Advanced export

Export tables and query results to **Excel (.xlsx)** with a bold, frozen header row and filters, or to **JSON Lines**. **Export all tables** writes a single workbook with one sheet per table, or one CSV / JSON / JSON Lines / SQL / Markdown file per table.

### Getting and activating Premium

1. Run **SQLite Forge: Free and Premium** (or click the edition in the status bar while a database is open) and choose a plan.
2. Your license key arrives by email.
3. Run **SQLite Forge: Activate Premium License…** and paste the key, or paste it into the page from step 1.

Each activation uses one device slot of your license. Move a license with **SQLite Forge: Deactivate Premium License on This Device**, or remove devices in the customer portal (**SQLite Forge: Manage Subscription**). Without a connection, Premium keeps working for 14 days after the last successful license check.

![The SQLite Forge Premium page](images/v0.6/account-free.png)

---

## Light, dark and high contrast

SQLite Forge uses your VS Code theme's colours, so it fits in with whatever theme you use.

![SQLite Forge in a light theme](images/light-theme.png)

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Arrow keys, <kbd>Tab</kbd>, <kbd>Home</kbd>, <kbd>End</kbd>, <kbd>PgUp</kbd>, <kbd>PgDn</kbd> | Move between cells |
| <kbd>Enter</kbd>, <kbd>F2</kbd>, or start typing | Edit the cell |
| <kbd>Enter</kbd> / <kbd>Tab</kbd> / <kbd>Esc</kbd> (while editing) | Update and move down / update and move right / cancel |
| <kbd>Shift+Enter</kbd> (while editing) | New line in the value |
| <kbd>Ctrl+Shift+0</kbd> | Set the cell to NULL |
| <kbd>Space</kbd>, <kbd>Ctrl+A</kbd> | Select the row, select all rows on the page |
| <kbd>Ctrl+C</kbd>, <kbd>Delete</kbd> | Copy the cell or rows, delete selected rows |
| <kbd>Ctrl+Z</kbd>, <kbd>Ctrl+Y</kbd> | Undo, redo a change to the database |
| <kbd>Ctrl+I</kbd> | Show or hide the Details panel |
| <kbd>Ctrl+F</kbd>, <kbd>Ctrl+P</kbd>, <kbd>Ctrl+E</kbd> | Search rows, find a table, open the SQL tab |
| <kbd>Ctrl+Enter</kbd>, <kbd>Ctrl+Shift+Enter</kbd> | Run the query, run the statement under the cursor |
| <kbd>Ctrl+S</kbd> | Save the file |

On macOS use <kbd>Cmd</kbd> instead of <kbd>Ctrl</kbd>.

## Settings

Settings are grouped under **SQLite Forge** in the Settings editor.

| Setting | Default | Description |
|---|---|---|
| `sqliteForge.pageSize` | `100` | Rows per page in the grid |
| `sqliteForge.maxQueryRows` | `5000` | Rows shown per query result (the full count is still reported) |
| `sqliteForge.historySize` | `200` | Query history entries kept per database |
| `sqliteForge.autoSave` | `false` | Write to the file after every change instead of on Save |
| `sqliteForge.autoReload` | `true` | Reload when another program changes the file (asks first if you have unsaved edits) |
| `sqliteForge.undoLimit` | `50` | Changes you can undo per open database (0 turns undo off; off for files over 128 MB) |
| `sqliteForge.openReadOnly` | `false` | Open databases read-only by default |
| `sqliteForge.foreignKeys` | `true` | Turn on `PRAGMA foreign_keys` when opening a database |
| `sqliteForge.workspace.findDatabases` | `true` | List the SQLite files of the open folders in the sidebar |
| `sqliteForge.workspace.exclude` | `**/{node_modules,.git,…}/**` | Folders to skip when looking for databases |
| `sqliteForge.workspace.maxResults` | `200` | Maximum databases listed in the sidebar |
| `sqliteForge.snapshots.maxPerDatabase` | `20` | Snapshots kept per database (Premium) |

## Troubleshooting

- **"This file is not a SQLite 3 database."** The file is encrypted (for example SQLCipher), empty, or another format. Encrypted databases aren't supported.
- **The editor doesn't show what my app just wrote.** Make sure `sqliteForge.autoReload` is on, or use **⋯ → Reload from disk**. Changes your app still holds in an open transaction aren't visible to any other program, including this one.
- **Save asks about a write-ahead log.** Another program has the database open in WAL mode. Close that program first, then save, so it doesn't overwrite your changes.
- **Undo isn't available.** Undo is off for files over 128 MB and while a transaction you started with `BEGIN` is still open. Hover the undo button to see why.
- **Large files feel slow.** The whole database is loaded into memory (SQLite compiled to WebAssembly), so files of several hundred MB need a matching amount of RAM. Long queries also block until they finish.
- **"Premium licenses are not on sale yet."** Your installed version was built before sales opened. Update the extension.
- **A license key is refused.** Check that you pasted the whole key. If it says the device limit is reached, deactivate SQLite Forge on another device or in the customer portal.
- **Premium says "paused" or "offline".** The license couldn't be verified. Connect to the internet and run **SQLite Forge: Check Premium License Now**.

## Privacy

- Your databases never leave your machine. SQLite Forge has no telemetry and no analytics.
- The **Free** edition never connects to the internet.
- With a **Premium** license, SQLite Forge contacts Polar.sh (the reseller) only to activate, check or deactivate your license key: about once a day (hourly while the license server can't be reached), plus when you click Check now. It sends the license key, the store's organization ID and a device label of the form `VS Code on Windows (3f2a91c0)`. The label holds a short hash of VS Code's anonymous machine ID, so you can tell your devices apart in the customer portal; it includes no hostname or user name.
- Snapshots are stored in VS Code's private extension storage on your machine.

## Security

- Your license key is kept in VS Code's secret storage (your operating system's keychain), never in settings or plain files.
- The extension contains no secret or access token; the license endpoints it uses are designed for public clients.
- The editor webview runs with a strict Content Security Policy (scripts only with a per-load random nonce, no remote content).
- Read-only mode is enforced by SQLite itself (`PRAGMA query_only`), not only by the user interface.
- Report security issues privately through [GitHub security advisories](https://github.com/OmairSaad/sqlite-forge-media/security/advisories/new).

## FAQ

**Will the features I use today stay free?** Yes. Everything that existed before Premium, and the new diagram, health checks, undo, read-only mode, query parameters and workspace finder, is free and stays free.

**Does it work offline?** Completely. Premium also works offline for 14 days after the last successful license check.

**Does SQLite Forge change my file when I just look at it?** No. Nothing is written until you save, and read-only mode makes accidental changes impossible.

**How many devices can I use Premium on?** As many as your license allows (shown on the Premium page). Each VS Code installation uses one.

**What happens when a subscription ends?** The Premium tools lock again at the next license check. Your databases, snapshots and everything Free keep working.

**Where do I report bugs or ask for features?** In the [issue tracker](https://github.com/OmairSaad/sqlite-forge-media/issues). The core of SQLite Forge is MIT-licensed ([LICENSE](LICENSE)); the Premium tools are under the [SQLite Forge Premium License](LICENSE-PREMIUM.md).

## Good to know

- The database is loaded into memory (SQLite compiled to WebAssembly). Other programs see your changes once you save.
- Encrypted databases (SQLCipher) are not supported.

## Credits

Database engine: [sql.js](https://github.com/sql-js/sql.js) (MIT), a WebAssembly build of [SQLite](https://sqlite.org) (public domain). Icons: [Codicons](https://github.com/microsoft/vscode-codicons) by Microsoft (CC BY 4.0). See ThirdPartyNotices.md.

"SQLite" is a registered trademark of Hipp, Wyrick & Company, Inc. SQLite Forge is an independent project and is not affiliated with or endorsed by the SQLite developers.
