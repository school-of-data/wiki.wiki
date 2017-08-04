Why is it so important to clear bad data?

  * To make it readable;
  * To make it consistent, structured;
  * To clean mispelling and different kinds of errors.

Common issues that our source could have

  * Zero replaces missing values;
  * Rows or values are duplicated;
  * Spelling is inconsistente;
  * Date formats are inconsistent.

In order to clean all these errors, we have a main tool to clean data: OpenRefine

OpenRefine can:

  * Edit cells;
  * Transform common situations (uppercase, lowercase, among others)
  * Consider a number as a text if it has a comma…That’s why you have to replace it by yourself.

Main formulas:

  * If you can to replace values, such as commas: value.replace (“,”, “”)
  * If you want a specific name from a column, create a new data column, rename it and use: value.split(“ ”)[0]

Case study:

If you want more information about how to use OpenRefine, go to www.antoniocucho.com, where you’ll find #RenuncióVillanueva case study.
