# updateBuilder(updating:table:on:idColumn:)

Creates an `SQLSelectBuilder` that can be extended or executed later.

``` swift
public func updateBuilder<Update>(
  updating model: Update,
  table: SQLExpression,
  on database: SQLDatabase,
  idColumn: SQLExpression = SQLIdentifier("id")
) throws -> SQLUpdateBuilder
where Update: Encodable, Update: Identifiable, Update.ID: Encodable 
```

Used to fetch a specific model by id.

## Parameters

  - id: The id of the model to update in the database.
  - table: The table identifier to update the model on.
  - database: The database to run the request on.
  - idColumn: The id column identifier, defaults to "id".
