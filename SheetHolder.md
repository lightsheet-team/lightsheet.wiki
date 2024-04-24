`SheetHolder` manages all instantiated `Sheet` objects. It is used when resolving sheet name references in formulas.\
`SheetHolder` can be accessed via `SheetHolder.getInstance()`, or optionally in `window.sheetHolder` if initialized.

`SheetHolder` implements methods for getting a `Sheet` by its `SheetKey` or name, as well as registering new `Sheet` objects.\
For example, a custom formula function may use `SheetHolder` to access its cell:
```ts
(cellPos: CellReference, value: string) => {
  const sheet = SheetHolder.getInstance().getSheet(cellPos.sheetKey)!;
  sheet.setCell(cellPos.column, cellPos.row, "1");
}