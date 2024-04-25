`CellStyle` holds information on the CSS applied on a cell, as well as the `Formatter` applied on the cell's contents. A `CellStyle` object can be assigned to a single cell, a column, row or an entire sheet. The style of a specific cell is a combination of combining styling with the following priority: Cell > Column > Row > Sheet.\
The class implements methods for combinatorial operations (merging and subtracting styles) and can be cloned using the inherited `clone` method.


`Formatter` is an abstract class that can be extended to implement a custom formatter. Lightsheet implements the `NumberFormatter` as an example of this, also included below. When implementing a custom formatter, the class must support cloning, i.e., all fields have types that extend `Cloneable` or are primitive.

```ts
import Formatter from "./formatter.ts";

export default class NumberFormatter extends Formatter {
  decimalDigits: number;

  constructor(decimalDigits: number) {
    super();
    this.decimalDigits = decimalDigits;
  }

  format(value: string): string | null {
    if (value === "") return "";

    const formatted = Number(value);
    if (isNaN(formatted)) return null;

    return formatted.toFixed(this.decimalDigits).toString();
  }
}
```