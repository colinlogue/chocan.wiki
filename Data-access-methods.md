All the methods that extend `DataSource` should implement this API. Using a made up class `SomeData` as an example:

## Static methods
| Return type         | Name and parameters | Description
| ------------------- | ------------------- | -----------
| SomeData            | retrieve(int ident) | Returns a SomeData object with the values of the row with the given ID.
| Vector\<SomeData\>    | retrieve_all()      | Returns a vector containing entries for each row in the table.

## Instance methods
| Return type         | Name and parameters | Description
| ------------------- | ------------------- | -----------
| void                | display()           | Prints a series of lines to the console displaying the column values, one line per data column.
| boolean             | write()             | Writes the data to the database. If it is a newly created object, creates a new row, otherwise updates the row.

## Specific classes
[[SessionData|SessionData]]