# Smart Table for LibreOffice Calc (Excel-style)

> **v2.1.8:** the dialog's "…" button now flags the range-selection request
> reliably (regardless of the code returned by `endExecute`), and a table must
> have **at least two columns**.

> **v2.1.8:** the creation dialog now matches Calc's native *Create Table*
> dialog: *Create Table* title, *Range* label, editable field, small "…" button
> for mouse selection, *Contains column labels* checkbox and OK/Cancel buttons.

> **v2.1.8:** new **Collapse/Expand table** command: hides or shows the data rows
> of the active table. Together with **Select whole table** you control the range
> and the view of the table.

> **v2.1.8:** the dialog **Range** field is editable: type a reference
> (e.g. `$Sheet1.$D$1:$E$10`) or press **Select range** to pick it with the
> mouse. The table is created on that range.

> **v2.1.8:** "Remove table" also clears all content in the range (data, text
> and formulas). "Convert to range" still keeps the data.

> **v2.1.8:** when "Table has headers" is unchecked, `Header1`, `Header2`… are
> created and the database range starts on that row, so filter buttons appear
> exactly on the header row.

> **v2.1.8:** real Excel-like growth: typing in the adjacent row expands the table
> (range, filters, banding and totals), and `Tab` on the last cell adds a new row.
> The Totals submenu now shows "Configure per column…" and the Rust planner uses
> each table's own band style.

> **v2.1.8:** the totals command shows the **Add totals** icon when there is no total row and **Remove totals** when there is one (conditional visibility of two commands).
>
> **v2.0:** multi-table support. Each table is named `Table1`, `Table2`, `Table3`…
> and keeps its own style, totals, filters, banding and navigation. Deleting one
> table removes only its own properties. The menu follows the table under the cursor.

Tested on **LibreOffice 26.8.1.1** (version 2.1.8). It brings to Calc the features
Excel has in its *Table* object and that Collabora/LO do not provide natively:

> **New in 2.1.8:** creating a table now asks **"Does the first row contain headers?"**.
> If you answer *No*, a new row with `Column 1`, `Column 2`… is inserted. Also,
> **calculated columns**: typing a formula in a data cell copies it down the column
> with adjusted relative references (up to the last data row, leaving totals alone).
>
> **New in 1.8:** buttons now have **dynamic state**: they are greyed out when not
> applicable (e.g. "Create smart table" inside a table, or any command before creating
> one) and shown normally when available. "Tab navigation" and the styles show a
> checkmark when active. A Python UNO component (`ti_protocolhandler.py`) emits
> `FeatureStateEvent`; the Basic logic is unchanged.
>
> **Fix in 1.7.3:** the *Tab navigation: on/off* button no longer accumulates key
> handlers. Each re-enable used to register a new `XKeyHandler`, so `Tab` advanced two
> cells at a time (and jumped rows at the edge). The handler is now installed once per
> session (`_TI_KeyListener`) and the button only toggles `_TI_KeyNav`.
>
> **New in 1.7:** added **Delete row**, **Delete column** and **Remove totals**, with
> their own icons. Active filters are preserved when updating the table and the
> dynamic name is no longer deleted/recreated (avoiding `#NAME?`).
>
> **Fix in 1.6.1:** added `TablaInteligenteLib/dialog.xlb`. Without it LibreOffice
> showed at startup *"Error loading the document's BASIC … dialog.xlb: General I/O
> error"*. The build now generates it automatically.
>
> **New in 1.6:** **tabular navigation**. `Tab` (and `Shift+Tab`) moves only through
> the table's cells, wrapping at the ends, without leaving the range and without
> losing the active cell. The **Select whole table** command marks the full range
> whenever you prefer Calc's native behaviour.
>
> **New in 1.5.2:** icons were redesigned in **Breeze style** (the KDE theme):
> 16×16 viewBox, filled shapes, `#232629` and `#3daee9` accent. They are packaged as
> 16px/26px PNG and BMP in `icons/raster/`. Regenerate with
> `python3 icons/generate_icons.py` and `python3 icons/generate_raster.py`.

> **New in 1.5:** the *Table Design* menu is now a persistent LibreOffice addon
> (no longer created from Basic), so it **no longer duplicates** when the table
> changes. It has *Styles* and *Totals* submenus, icons on every command and a native
> toolbar. Header text uses automatic contrast (dark on the grey style, white elsewhere).
>
> **New in 1.4:** the ribbon commands now have **SVG icons** in the Colibre style
> (LibreOffice's icon theme). The 19 icons live in `icons/` and can be regenerated
> with `python3 icons/generate_icons.py`.
>
> **New in 1.3:** the extension is **self-contained**: it includes the Basic code in
> its own library `TablaInteligenteLib`. You no longer need to paste the macro into
> *My Macros → Standard → Module1*. If the commands in the *Smart table* menu and the
> ribbon buttons did not work before, that dependency was the cause.

- A named database range (the equivalent of an Excel table).
- AutoFilter on the header row.
- Styled, frozen header.
- Alternating row **banding** via conditional formatting: it adapts when rows are added.
- **Configurable total row per column**: SUM, AVERAGE, COUNT, MAX, MIN or None, selected from a drop-down; it uses `SUBTOTAL` so active filters are respected.
- **Automatic growth** through the defined name `rngTablaInteligente` (`OFFSET` + `COUNTA`).
- **Gallery of 6 styles** (blue, green, orange, red, grey, purple) that changes the header, band and total row, and is preserved when rows or columns are added.
- **Persistent "Table Design" menu** installed by the extension (menu bar and ribbon), with *Styles* and *Totals* submenus.
- Buttons on the **Notebookbar (ribbon)**, under the *Extensions* tab.

> Note: Collabora Office lets you style a range as a table, but it is not a "smart"
> table: it has no real total row, no structured references and no automatic growth.
> This macro fills exactly that gap.

## Files

| File | Purpose |
|---|---|
| `TablaInteligente.oxt` | Complete extension: menu, ribbon **and** bundled Basic code |
| `ModuloTablaInteligente.bas` | Basic source code (optional, only for customisation) |
| `TablaInteligenteLib/` | Basic library bundled inside the `.oxt` |
| `Addons.xcu`, `description.xml`, `META-INF/manifest.xml` | Sources of the `.oxt` (in case you want to rebuild it) |
| `icons/` | 19 Breeze-style SVGs + `generate_icons.py` and `generate_raster.py` |
| `generate_addons.py` | Generates `Addons.xcu` (menu, submenus, ribbon, toolbar and icons) |
| `build_oxt.py` | Rebuilds the `.oxt` reproducibly (Basic + icons) |
| `PUBLISHING.md`, `i18n/` | Guide to publish on extensions.libreoffice.org and translate the add-on |
| `rust/` | Ongoing migration: Rust logic, CLI planner and UNO bridge (see `rust/README.en.md`) |
| `docs/MANUAL.es.md`, `docs/MANUAL.en.md` | Detailed manuals in Spanish and English |

## Installation

### 1. The extension (only required step)

1. **Tools → Extension Manager → Add…**
2. Select `TablaInteligente.oxt` and accept.
3. **Restart LibreOffice**.

From the terminal:

```bash
unopkg add TablaInteligente.oxt
```

If an older version is installed, remove it first:

```bash
unopkg remove org.tablainteligente.calc
```

Installation automatically creates the library **TablaInteligenteLib** in
*My Macros*, with `Module1` inside. **Do not paste anything manually.**

### 2. Optional Basic source

`ModuloTablaInteligente.bas` is included only as a reference if you want to change
colours, `SUBTOTAL` codes or add commands. If you edit it, you must rebuild the
`.oxt` (the bundled library is the one that runs).

### 3. Optional keyboard shortcut

**Tools → Customize → Keyboard**, find the macro
`My Macros → TablaInteligenteLib → Module1 → CrearTablaInteligente` and assign,
for example, `Ctrl+Shift+T`.

## Usage

1. Select your data range (with the header in the first row).
2. Run **Create smart table** from:
   - the **Table Design → Create smart table** menu (installed by the extension),
   - the shortcut you assigned, or
   - the **Extensions** tab of the ribbon.
3. The **Table Design** menu is always available in the menu bar and ribbon; it is
   never created or duplicated from Basic. `Tab` moves only inside the table.

### Table Design menu options

| Option | Action |
|---|---|
| Create smart table | Converts the selection into a table |
| **Styles → Blue / Green / Orange / Red / Grey / Purple** | Applies the colour gallery (header, band and totals) |
| **Totals → Apply total row** | Writes the chosen function for each column |
| **Totals → Configure per column…** | Opens the dialog with one drop-down per column |
| **Select whole table** | Selects the entire database range |
| **Tab navigation: on/off** | Enables/disables Tab wrapping inside the table |
| Toggle filters | Shows/hides the filter buttons |
| Insert row / Insert column | Inserts at the end of data and updates the range |
| **Delete row / Delete column** | Deletes the data row/column and reindexes functions |
| **Add / Remove totals** | Toggles the total row (the label changes automatically) |
| **Remove table** | Removes the table object while keeping the data |
| Update range | Recreates the database range and the dynamic name |
| Convert to range | Removes filters, banding, names and menu |

### Configurable total row

1. With the cursor inside the table, open **Table Design → Totals → Configure per column…**
   (or the **Configure totals** button on the ribbon).
2. The dialog shows **one row per data column** with the header name and a drop-down
   containing: `None`, `SUM`, `AVERAGE`, `COUNT`, `MAX`, `MIN`.
3. Choose the function for each column and click **OK**. The `Total` row is created
   or updated with the corresponding formulas. **Cancel** changes nothing.

| Chosen function | Generated formula | SUBTOTAL code |
|---|---|---|
| SUM (default) | `=SUBTOTAL(109;B2:B10)` | 109 |
| AVERAGE | `=SUBTOTAL(101;B2:B10)` | 101 |
| COUNT | `=SUBTOTAL(103;B2:B10)` | 103 |
| MAX | `=SUBTOTAL(104;B2:B10)` | 104 |
| MIN | `=SUBTOTAL(105;B2:B10)` | 105 |
| None | empty cell | — |

Because it uses `SUBTOTAL`, results **ignore rows hidden by a filter** and also ignore
other `SUBTOTAL` cells, so you can reapply totals without double counting. The first
column is reserved for the `Total` label.

### Style gallery

The **Styles** submenu changes the colour of the header, the alternating rows and
the total row, like Excel's gallery:

| Style | Header | Band | Totals |
|---|---|---|---|
| Blue | `#4472C4` | `#F2F4F8` | `#D9E2F3` |
| Green | `#549966` | `#EDF6EE` | `#D6EAD8` |
| Orange | `#ED7D31` | `#FCF0E7` | `#FADFC6` |
| Red | `#C0504D` | `#FAEEEE` | `#F0D7D6` |
| Grey | `#7F7F7F` | `#F5F5F5` | `#E0E0E0` |
| Purple | `#7054B1` | `#F3F0FA` | `#E0D8F2` |

The chosen style is stored in the document (hidden name `_TI_Estilo`), so it survives
adding rows, columns or the total row, and reopening the file.

### On the ribbon (Notebookbar)

Buttons appear on the **Extensions** tab: create table, totals, configure, filters,
insert/delete row and column, select table, Tab navigation, update/convert range,
remove totals and the 6 styles. The full
*Table Design* menu is also reachable from the **☰ (Menu)** button of the ribbon
if the classic menu bar is enabled.

## Using the data in formulas

The name `rngTablaInteligente` points only to the data (no header or totals) and
grows automatically when you type new rows in the first column:

```excel
=SUM(rngTablaInteligente)
=COUNTA(rngTablaInteligente)
```

## Verification performed

Tested on LibreOffice 26.8.1.1 through UNO:

- Correct registration of `OfficeMenuBar` and `OfficeNotebookBar` configuration.
- The extension installed **without pasting any macro** dispatches the menu command:
  `TablaInteligenteLib` available, database range created and header coloured.
- v1.4/v1.5: 19 SVGs plus 16/26px PNG/BMP registered through `ImageIdentifier` and
  `AddonUI/Images`; all commands resolve their icon inside the installed package.
- v1.5: persistent menu with submenus, toolbar and contrast-aware text.
- v1.6: Tab navigation verified through UNO: `(1,1) → (2,1) → (0,2) → (1,2) → (2,2)`
  in a 3×3 table, returning `True` (key consumed); whole-table selection and
  on/off toggle also verified.
- Basic module compilation and separate execution of every command.
- Creation of the database range, AutoFilter, header style, dynamic name, total row
  (`SUBTOTAL` with correct values), toggling filters and inserting rows.
- Style gallery: colour changes and persistence when creating the total row and
  inserting columns (new header keeps the same colour).
- Configurable totals: `SUBTOTAL` 109/101/103/104/105 and `None`, with a range that
  always excludes the total row, and flag cleanup when converting to range.

## Rust migration

The domain logic has already been ported to Rust in `rust/`: styles, `SUBTOTAL`
codes, dynamic range formulas and action-plan generation, with 8 tests and a
verified Python UNO bridge. The user interface (menu, ribbon and dialog) remains in
Basic while a native UNO component using `rust_uno` is prepared. See
`rust/README.en.md` (English) and `rust/README.md` (Spanish).

## Known limitations

- Excel's literal **structured references** (`=Table[Column]`) do not exist;
  use the defined name `rngTablaInteligente` instead.
- **Growth** is based on `COUNTA` of the first column: that column must be filled in
  every new row.
- The ribbon tab is called *Extensions*: LibreOffice does not allow an extension to
  create its own contextual tab like Excel's *Table Design*.
- When reopening a document, Tab navigation is reactivated by `TI_AlAbrir` (bind it to
  the *Open document* event in Tools → Customize → Events). The menu is persistent.

| `images/` | Logo (`logo.svg`, `logo.png`, `logo_small.png`) and extension icon |
[README.en.md](https://github.com/user-attachments/files/35649576/README.en.md)
[README.md](https://github.com/user-attachments/files/35649575/README.md)
