# Extensions on EitherIO

## Initializers

### `init(_:)`

Create a new `EitherIO` from an event loop future.

``` swift
public init(_ eventLoopFuture: @escaping @autoclosure () -> EventLoopFuture<A>) 
```

## Methods

### `catching(_:)`

Return an `EitherIO` from a closure that can throw errors.

``` swift
public static func catching(_ work: @escaping () throws -> EitherIO) -> EitherIO 
```

### `catching(_:)`

Return an `EitherIO` from a closure that can throw errors.

``` swift
public static func catching(_ work: @escaping () throws -> Void) -> EitherIO 
```

### `unwrap(errorMessage:)`

``` swift
public func unwrap<B>(errorMessage: String) -> EitherIO<Error, B> where A == B? 
```

### `respondJson(on:testing:)`

``` swift
public func respondJson<B>(
    on connection: Conn<StatusLineOpen, B>,
    testing: Bool = false
  ) -> IO<Conn<ResponseEnded, Data>> 
```

### `respondJson(on:testing:)`

``` swift
public func respondJson<B>(
    on connection: Conn<StatusLineOpen, B>,
    testing: Bool = false
  ) -> IO<Conn<ResponseEnded, Data>> 
```
