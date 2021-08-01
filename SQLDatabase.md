# Extensions on SQLDatabase

## Methods

### `run(_:)`

Run a raw query on the database. Returning the future as an `EitherIO` type.

``` swift
public func run(_ query: SQLQueryString) -> EitherIO<Error, Void> 
```

#### Parameters

  - query: The raw query to run on the database.
