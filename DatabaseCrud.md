# DatabaseCrud

A namespace for creating common database crud operations, used in database clients.

``` swift
public enum DatabaseCrud 
```

## Methods

### `delete(from:on:idColumn:)`

Creates a function that can be used to delete a model by id from the database.

``` swift
public static func delete<ID>(
    from table: SQLExpression,
    on database: SQLDatabase,
    idColumn: SQLExpression = SQLIdentifier("id")
  ) -> (ID) -> EitherIO<Error, Void>
  where ID: Encodable 
```

#### Parameters

  - table: The table identifier to delete the model from.
  - database: The database to run the request on.
  - idColumn: The id column identifier, defaults to "id".

### `fetch(from:on:)`

Creates a function that can be used to fetch all models from the database.

``` swift
public static func fetch<Model>(
    from table: SQLExpression,
    on database: SQLDatabase
  ) -> () -> EitherIO<Error, [Model]>
  where Model: Decodable 
```

#### Parameters

  - table: The table identifier to delete the model from.
  - pool: The connection pool to run the request on.

### `fetchId(from:on:idColumn:)`

Creates a function that can be used to fetch a model by id from the database.

``` swift
public static func fetchId<ID, Model>(
    from table: SQLExpression,
    on database: SQLDatabase,
    idColumn: SQLExpression = SQLIdentifier("id")
  ) -> (ID) -> EitherIO<Error, Model>
  where ID: Encodable, Model: Decodable 
```

#### Parameters

  - table: The table identifier to delete the model from.
  - pool: The connection pool to run the request on.
  - idColumn: The id column identifier, defaults to "id".

### `insert(to:on:)`

Creates a function that can be used to insert a model into the database.

``` swift
public static func insert<Insert, Model>(
    to table: SQLExpression,
    on database: SQLDatabase
  ) -> (Insert) -> EitherIO<Error, Model>
  where Insert: Encodable, Model: Decodable 
```

#### Parameters

  - table: The table identifier to delete the model from.
  - pool: The connection pool to run the request on.

### `update(table:on:idColumn:)`

Creates a function that can be used to update a model by id in the database.

``` swift
public static func update<Update, Model>(
    table: SQLExpression,
    on database: SQLDatabase,
    idColumn: SQLExpression = SQLIdentifier("id")
  ) -> (Update) -> EitherIO<Error, Model>
  where Update: Encodable, Update: Identifiable, Update.ID: Encodable, Model: Decodable 
```

#### Parameters

  - table: The table identifier to delete the model from.
  - pool: The connection pool to run the request on.
  - idColumn: The id column identifier, defaults to "id".
