## Sheet
`Sheet.ts` implements the engine for managing data in a spreadsheet. `Sheet` holds and manages all information related to a spreadsheet's structure, such as column and row definitions, cell styling and cell data.

`Sheet` exposes a variety of methods for accessing and manipulating its data, including `setCellAt(column, row, value)` and `getCellInfoAt(column, row)`. The API provides wrappers for these methods, translating data into internal types when necessary. Note that if private methods of `Sheet` are accessed, the guarantees for data integrity described below may be violated if used improperly.

`Sheet` maintains its data structures to guarantee that any empty `Cell`, `Column` or `Row` objects are omitted. As a result, a Sheet can hold large spreadsheets with sparse data while being fairly memory efficient. Furthermore, as all sheet data is indexed, the size of a spreadsheet should not have a noticeable effect on performance when accessing or manipulating data.

## Cell
A cell object holds the values of a single cell, as well as information on incoming and outgoing references. The value fields of `Cell` differentiate between the raw value (i.e., user input), the resolved value of the cell's formula and the resolved value with the cell's [Formatter](/lightsheet-team/lightsheet/wiki/CellStyle-&-Formatter) applied. 

`referencesIn` holds information on other cells whose formulas refer to this cell, and `referencesOut` holds information on other cells referred to by this cell's formula. Note that these references may point to cells in other sheets. These containers are maintained by `Sheet`.

### CellState
The state of a cell differs from `CellState.OK` when an error is encountered in the process of resolving a cell's values. These errors include invalid syntax in the cell's formula and the cell's formatter not being applicable to the cell's contents.

## Column, Row & CellGroup
`Column` and `Row` objects inherit the generic `CellGroup` type. This allows for less duplicate code, as internally columns and rows are treated equally.\
`CellGroup` holds a map of CellKeys in the group (`cellIndex`), indexed by the opposing group's key. For example, if a cell is set at (column A, row A), column A would index the cell's key by row A's key, and row A would index the cell's key by column A's key. 

Additionally, a map of cell-specific styling (`cellFormatting`) is contained in the group with the same indexing principle. Note that even though an entry for one `CellStyle` is created in both the cell's associated column and row `cellFormatting` maps, the entries refer to the same `CellStyle` object in memory.