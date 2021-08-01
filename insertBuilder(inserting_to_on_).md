# insertBuilder(inserting:to:on:)

Creates an `SQLInsertBuilder` that can be extended or executed later.

``` swift
public func insertBuilder<Insert>(
  inserting model: Insert,
  to table: SQLExpression,
  on database: SQLDatabase
) throws -> SQLInsertBuilder
where Insert: Encodable 
```

Used to insert a new model.

## Parameters

  - model: The model to insert in the database.
  - table: The table identifier to insert the model.
  - database: The database to run the request on.
  - idColumn: The id column identifier, defaults to "id".
