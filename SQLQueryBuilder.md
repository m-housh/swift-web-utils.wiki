# Extensions on SQLQueryBuilder

## Methods

### `run()`

Wraps the default query in one that returns an `EitherIO` type instead of an `EventloopFuture`.

``` swift
public func run() -> EitherIO<Error, Void> 
```
