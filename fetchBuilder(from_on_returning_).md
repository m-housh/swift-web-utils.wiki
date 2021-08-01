# fetchBuilder(from:on:returning:)

Creates an `SQLSelectBuilder` that can be extended or executed later.

``` swift
public func fetchBuilder(
  from table: SQLExpression,
  on database: SQLDatabase,
  returning columns: NonEmptyArray<String> = .init(.all)
) -> SQLSelectBuilder 
```

Typically used to fetch all / a list of models from the database.

## Parameters

  - table: The table identifier to fetch the model from.
  - database: The database to run the request on.
  - columns: The columns to return from the table, defaults all columns.
