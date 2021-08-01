# Extensions on SQLQueryFetcher

## Methods

### `first(decoding:)`

Wraps the default query in one that returns an `EitherIO` type instead of an `EventloopFuture`.

``` swift
public func first<D>(decoding: D.Type) -> EitherIO<Error, D?> where D: Decodable 
```

#### Parameters

  - decoding: The type to decode from database request.

### `all(decoding:)`

Wraps the default query in one that returns an `EitherIO` type instead of an `EventloopFuture`.

``` swift
public func all<D>(decoding: D.Type) -> EitherIO<Error, [D]> where D: Decodable 
```

#### Parameters

  - decoding: The type to decode from database request.

### `run()`

Wraps the default query in one that returns an `EitherIO` type instead of an `EventloopFuture`.

``` swift
public func run() -> EitherIO<Error, Void> 
```
