`CellStyle` holds information on the CSS applied on a cell, as well as the `Formatter` applied on the cell's contents.\
The class implements methods for combinatorial operations (merging and subtracting styles) and can be cloned using the inherited `clone` method.


`Formatter` is an abstract class that can be extended to implement a custom formatter. Lightsheet implements the `NumberFormatter` as an example of this.\
Formatters should also support cloning: any fields in a class extending `Formatter` should have primitive types or also extend `Cloneable`.