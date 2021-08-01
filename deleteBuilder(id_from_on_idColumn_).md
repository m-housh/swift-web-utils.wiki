# deleteBuilder(id:from:on:idColumn:)

Creates an `SQLDeleteBuilder` that can be extended or executed later.

``` swift
public func deleteBuilder<ID>(
  id: ID,
  from table: SQLExpression,
  on database: SQLDatabase,
  idColumn: SQLExpression = SQLIdentifier("id")
) -> SQLDeleteBuilder
where ID: Encodable 
```

## Parameters

  - id: The id of the model to delete from the database.
  - table: The table identifier to delete the model from.
  - database: The database to run the request on.
  - idColumn: The id column identifier, defaults to "id".
