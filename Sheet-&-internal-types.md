## Sheet
`Sheet.ts` implements the engine for managing data in a spreadsheet view. `Sheet` and its internal types use heavy indexing to ensure that common spreadsheet operations can be done efficiently. In `Sheet`, rows and columns are indexed by their `position` field in `sheet.columnPositions` / `sheet.rowPositions`. Indexing in column and row objects is also described later in this article.

`Sheet` exposes a variety of methods for accessing and manipulating its data, including `setCellAt(column, row, value)` and `getCellInfoAt(column, row)`. Note that if accessing private methods of `Sheet`, the guarantees described below may be violated if used improperly.

`Sheet` maintains its data structures to guarantee that any empty `Cell`, `Column` or `Row` objects are omitted. This means that the core can store large sheets with sparse data while being very memory efficient. However, when working with large amounts of data, the heavy indexing may use a substantial amount of memory.

## Cell
A cell object holds the values of a single cell, as well as information on incoming and outgoing references. The value fields differentiate between the raw value (i.e., user input), the resolved value of the cell's formula and the resolved value with the cell's [Formatter](/lightsheet-team/lightsheet/wiki/CellStyle-&-Formatter) applied. `referencesIn` holds information on other cells whose formulas refer to this cell, and `referencesOut` holds information on other cells referred to by this cell's formula. These containers are maintained by `sheet.ts`.

### CellState
The state of a cell differs from `CellState.OK` when an error is encountered in the process of resolving a cell's values. These errors include invalid syntax in the cell's formula and the cell's formatter not being applicable to the cell's contents.

## Column, Row & CellGroup
`Column` and `Row` object inherit a generic `CellGroup` object. This allows for less duplicate code, as internally columns and rows are treated equally.\
`CellGroup` holds a map of cells in the group (`cellIndex`), indexed by the opposing group's key. Additionally, a map for cell-speficic styling `cellFormatting`) is contained in the group with the same indexing principle.