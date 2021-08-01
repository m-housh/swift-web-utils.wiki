# fetchIdBuilder(id:from:on:idColumn:returning:)

Creates an `SQLSelectBuilder` that can be extended or executed later.

``` swift
public func fetchIdBuilder<ID>(
  id: ID,
  from table: SQLExpression,
  on database: SQLDatabase,
  idColumn: SQLExpression = SQLIdentifier("id"),
  returning columns: NonEmptyArray<String> = .init(.all)
) -> SQLSelectBuilder
where ID: Encodable 
```

Used to fetch a specific model by id.

## Parameters

  - id: The id of the model to delete from the database.
  - table: The table identifier to fetch the model from.
  - database: The database to run the request on.
  - idColumn: The id column identifier, defaults to "id".
  - columns: The columns to return from the table, defaults all columns.
