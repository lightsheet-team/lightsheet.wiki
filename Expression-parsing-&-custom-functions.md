Lightsheet uses [mathjs](https://www.npmjs.com/package/mathjs) for evaluating cell formulas (i.e., "=1+2" -> "3"). By default, only basic math operations are included to minimize package size. The mathjs components in the build can be configured in `expressionHandler.ts` (see [mathjs docs on customization](https://mathjs.org/docs/expressions/customization.html)).

The Lightsheet API allows for adding custom functions to formula parsing via `Lightsheet.registerFunction(name, function)`. Custom function names are case-insensitive.

Below is an example of registering a custom function that calculates the average value of cells in the provided range. After registering, the function can be invoked by using it in a cell formula, for example `"=average(A1:A3)"`. Note that parameters referring to cells are translated by ExpressionHandler (e.g., `A1` -> `"1"`, `A1:A3` -> `["1", "2", "3"]`).
```ts
LightSheet.registerFunction("average", (_, values: string[]) => {
  let sum = 0;
  values.forEach((value) => {
    sum += parseFloat(value);
  });
  return `${sum / values.length}`;
});
```

The first parameter passed to a custom function is a `CellReference` object, also defined below. Its values may be used to access and modify the cell invoking the function and any data in its sheet. Below is an example function that assigns values to nearby cells using the `CellReference` object and [SheetHolder](/lightsheet-team/lightsheet/wiki/SheetHolder).
```ts
export type CellReference = {
  sheetKey: SheetKey;
  column: ColumnKey;
  row: RowKey;
};
```
```ts
LightSheet.registerFunction(
  "spread",
  (cellRef: CellReference, value: string) => {
    const sheet = SheetHolder.getInstance().getSheet(cellRef.sheetKey)!;
    const colPos = sheet.getColumnIndex(cellRef.column)! + 1;
    const rowPos = sheet.getRowIndex(cellRef.row)!;
    for (let i = colPos; i < colPos + value.length; i++) {
      sheet.setCellAt(i, rowPos, value[i - colPos]);
    }
    return value;
  },
);

