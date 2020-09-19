*Variables available in expressions*

## Variables

| variable name | meaning                                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `value`       | the value of the cell in the base column of the current row; can be `null`                                               |
| `row`         | the current row; an object with more fields, with details below                                                          |
| `cells`       | the cells of the current row, with fields that correspond to the column names; more details below                        |
| `cell`        | the cell in the base column of the current row; an object with fields; more details below                                |
| `recon`       | the recon object of a cell returned from a reconciliation service or provider; an object with fields; more details below |
| `record`      | one or more rows grouped together to form a record; an object with fields; more details below                            |
| `rowIndex`    | index of current row                                                                                                     |

## Constants

| name          | meaning                                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `true`        | the boolean constant `true`                                                                                              |
| `false`       | the boolean constant `false`                                                                                             |
| `PI`          | the constant PI from Java's Math.PI (ie 3.1415...)                                                                       |

### Row

A `row` object has a few fields, which can be accessed with a dot
operator or with square brackets: `row.index`, `row["index"]`, much like
in Javascript.

| field name        | meaning                                                                           |
| ----------------- | --------------------------------------------------------------------------------- |
| `row.index`       | zero-based index of the current row                                               |
| `row.cells`       | the cells of the row, same as the "cells" variable above                          |
| `row.columnNames` | the column names of the row (i.e. the column names in the project)                |
| `row.starred`     | boolean, indicating if the row is starred                                         |
| `row.flagged`     | boolean, indicating if the row is flagged                                         |
| `row.record`      | the Record object containing the current row, same as the `record` variable above |

### Cells

The `cells` object, which can also be accessed as `row.cells`, has
fields that correspond to the data column names. For example,
`cells.Foo` returns a `cell` object representing the cell in the column
named Foo of the current row. If the column name has spaces, use the
square bracket method, e.g., `cells["Postal Code"]`.

When you need to get the value of the cells variable itself, you need
.value at the end, e.g.,

    cells["column name"].value

When you need to set or mass edit the values of the columns cells, then
you can simply use a GREL expression within quotes, such as just

    "San Francisco Bay"

Alternatively, you can use a [Faceting](Facet) which has a built-in edit
link next to each value in the Facet panel that allows you to replace
large quantities of cell values in one shot.

### Cell

A `cell` object contains all the data of a cell and stored as a single object that has two fields.

**NOTE:** You can use `cell` on it's own in the Expression editor to copy all the contents of a column to another column (although
the preview will only show a small representation `[object Cell]`, it will actually copy all the cell's data! Try this with "Edit Column -> Add Column based on this column ...")

| field name          | meaning                                                                              | deeper fields
| ------------        | ------------------------------------------------------------------------------------ | ----------------------------
| `cell`              | an object containing the entire contents of the cell (including `cell.value` and `cell.recon`) | `.value` `.recon` `.errorMessage`
| `cell.value`        | the value in the cell, which can be null, a string, a number, a boolean, or an error |
| `cell.recon`        | an object encapsulating the reconciliation results for that cell                     |
| `cell.errorMessage` | returns the message of an EvalError instead of the error object itself. Use `cell.value` to return the error object if needed |
                    
### Recon

A `cell.recon` object has a few fields

| field name              | meaning                                                              | deeper fields                                                    |
| ----------------------- | -------------------------------------------------------------------- | --------------------------------------------- |
| `cell.recon.judgment`   | a string that is one of: "matched", "new", "none"                    |                                                                  |
| `cell.recon.judgmentAction`   | a string that is one of: "single", "similar" (single means the reconcilation judgement was only applied to that cell, while similar means the judgement was applied to all similar cells                     |                                                                  |
| `cell.recon.judgmentHistory`   | a number that is the epoch timestamp (in milliseconds) of when the reconcilation judgement was made for the cell                    |                                                                  |
| `cell.recon.matched`    | a boolean, true if judgment is "matched"                             |                                                                  |
| `cell.recon.match`      | null, or the recon candidate that has been matched against this cell | `.id` `.name` `.type`                                            |
| `cell.recon.best`       | null, or the highest scoring recon candidate from the reconciliation service | `.id` `.name` `.type` `.score`                                   |
| `cell.recon.features`   | an object encapsulating reconciliation features                      | `.typeMatch` `.nameMatch` `.nameLevenshtein` `.nameWordDistance` |
| `cell.recon.candidates` | an object encapsulating the default 3 candidates                     | `.id` `.name` `.type` `.score`                                   |

`cell.recon.candidates` array can be accessed with something like:

    forEach(cell.recon.candidates,v,v.id).join(",")

A recon candidate object has a few deeper fields: `id`, `name`, `type`,
and `score`, whose meanings are obvious. `type` is an array of type IDs.
So, the id of the best candidate can be accessed as any one of

  - `recon.best.id`
  - `cell.recon.best.id`
  - `row.cells["` (current column's name here) `"].recon.best.id`

You get the idea.

A `features` object has the following fields:

  - `typeMatch`, `nameMatch`: booleans, indicating whether the best
    candidate matches the intended reconciliation type and whether the
    best candidate's name matches the cell's text exactly
  - `nameLevenshtein`, `nameWordDistance`: numbers computed by comparing
    the best candidate's name with the cell's text; larger numbers mean
    bigger difference

### Record

A `record` object encapsulates one or more rows that are grouped
together. For example, the following data set has 2 records, the first
grouping 2 rows and the second grouping 3 rows:

| row | author          | book                                               | date |
| --- | --------------- | -------------------------------------------------- | ---- |
| 1\. | Neal Stephenson | Anathem                                            | 2009 |
| 2\. |                 | Snow Crash                                         | 2000 |
| 3\. | J.K. Rowling    | Harry Potter and the Half-Blood Prince             | 2006 |
| 4\. |                 | Harry Potter and the Order of the Phoenix (Book 5) | 2005 |
| 5\. |                 | Harry Potter and the Chamber of Secrets (Book 2)   | 2000 |

A `record` object has a few fields, which can be accessed with a dot
operator or with square brackets: `record.index`, `record["index"]`,
much like in Javascript.

| field name            | meaning                                              | example                                                                                 |
| --------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `record.index`        | zero-based index of the current record               | evaluating `row.record.index` on row 2 returns `0`                                      |
| `record.cells`        | the cells of the row                                 | evaluating `row.record.cells.book.value` on row 2 returns `[ "Anathem", "Snow Crash" ]` |
| `record.fromRowIndex` | zero based index of the first row in the record      | evaluating `row.record.fromRowIndex` on row 2 returns `0`                               |
| `record.toRowIndex`   | index of the last row in the record + 1 (ie next row)| evaluating `row.record.toRowIndex` on row 2 returns `2`                                 |
| `record.rowCount`     | count of the number of rows in the record            | evaluating `row.record.rowCount` on row 2 returns `2`                                 |
