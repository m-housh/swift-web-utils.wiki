# Extensions on Router

## Methods

### `delete()`

Create a router matching on a `DELETE` request.

``` swift
public static func delete() -> Router<Void> 
```

### `get()`

Create a router matching on a `GET` request.

``` swift
public static func get() -> Router<Void> 
```

### `head()`

Create a router matching on a `HEAD` request.

``` swift
public static func head() -> Router<Void> 
```

### `options()`

Create a router matching on an `OPTIONS` request.

``` swift
public static func options() -> Router<Void> 
```

### `patch()`

Create a router matching on a `PATCH` request.

``` swift
public static func patch() -> Router<Void> 
```

### `post()`

Create a router matching on a `POST` request.

``` swift
public static func post() -> Router<Void> 
```

### `put()`

Create a router matching on a `PUT` request.

``` swift
public static func put() -> Router<Void> 
```

### `end()`

Ends the router ensuring all path components have been consumed.

``` swift
public func end() -> Router 
```

In my testing if you experience errors where routes that use the same method are not getting matched,
unless specified in a certain order when creating a router it's possibly because of not calling `end`.

**Example**

``` 
enum TestRouter {
  case fetch
  case fetch(id: Int)
}

let router1: Router<TestRouter> = .routes(
  .get()
    .path("test")
    .case(/TestRouter.fetch),
  .get()
    .path("test")
    .pathParam(.int)
    .case(/TestRouter.fetch(id:))
)
 // router1 will not match on `GET` /test/42, but will match on `GET` /test

let router2: Router<TestRouter> = .routes(
  .get()
    .path("test")
    .pathParam(.int)
    .case(/TestRouter.fetch(id:)),
  .get()
    .path("test")
    .case(/TestRouter.fetch)
)
 // router2 would work as expeced and match on `GET` /test/42 and `GET` /test

let router3: Router<TestRouter> = .routes(
  .get()
    .path("test")
    .case(/TestRouter.fetch)
    .end(),
  .get()
    .path("test")
    .pathParam(.int)
    .case(/TestRouter.fetch(id:))
    .end()
)
 // router3 would work as expeced and match on `GET` /test/42 and `GET` /test
```

### `path(_:)`

Adds a path component to match the route on.

``` swift
public func path(_ string: String) -> Router 
```

#### Parameters

  - path: The path component.

### `path(_:)`

Adds multiple path components to match the route on.

``` swift
public func path(_ components: NonEmptyArray<String>) -> Router 
```

#### Parameters

  - components: The path components.

### `path(_:)`

Adds multiple path components to match the route on.

``` swift
public func path(_ components: String...) -> Router 
```

#### Parameters

  - components: The path components.

### `pathParam(_:)`

Adds a path parameter to match the route on, and converts it to the appropriate type.

``` swift
public func pathParam<B>(_ param: PartialIso<String, B>) -> Router<B> 
```

#### Parameters

  - param: The partial isomorphism used to parse the path component.

### `` `case`(_:chainingTo:) ``

Embeds a router in an enum case.

``` swift
public static func `case`<B>(_ casePath: CasePath<A, B>, chainingTo router: Router<B>) -> Router 
```

This is helpful when you have an enum case that really only is a container for a router that does the actual routing.

#### Parameters

  - casePath: The enum case to embed the router in.
  - router: The router that handles the routes.

### `` `case`(_:chainingTo:) ``

Embeds a router in an enum case.

``` swift
public static func `case`<B>(
    _ casePath: CasePath<A, B>, chainingTo router: @escaping () -> Router<B>
  ) -> Router 
```

This is helpful when you have an enum case that really only is a container for a router that does the actual routing.

#### Parameters

  - casePath: The enum case to embed the router in.
  - router: The router that handles the routes.

### `` `case`(_:) ``

Embeds the parsed parameters / body into an enum case, based on it's case path.

``` swift
public func `case`<B>(_ casePath: CasePath<B, A>) -> Router<B> 
```

#### Parameters

  - casePath: The case path to embed the data in.

### `tuple(_:_:)`

Combines routers returning the parsed results as a tuple.

``` swift
public func tuple<B, C>(_ lhs: Router<B>, _ rhs: Router<C>) -> Router<(B, C)> 
```

This is helpful when you need to embed the parsed data into an enum case path that takes multiple parameters.

#### Parameters

  - lhs: The first parsed component of the tuple.
  - rhs: The second parsed component of the tuple.

### `tuple(_:)`

Combines the current router with another one returning the parsed results as a tuple.

``` swift
public func tuple<B>(_ rhs: Router<B>) -> Router<(A, B)> 
```

This is helpful when you need to embed the parsed data into an enum case path that takes multiple parameters.

#### Parameters

  - rhs: The second parsed component of the tuple.

### `queryParam(_:_:)`

Parses an optional query parameter and converts it to the appropriate type.

``` swift
public func queryParam<B>(_ key: String, _ param: PartialIso<String?, B>) -> Router<B> 
```

#### Parameters

  - key: The query parameter's key.
  - param: The partial isomorphism used to convert the parameter to the appropriate type.

### `jsonBody(_:encoder:decoder:)`

Parses the body as json, decoding to the appropriate type.

``` swift
public func jsonBody<B>(
    _ type: B.Type,
    encoder: JSONEncoder = .init(),
    decoder: JSONDecoder = .init()
  ) -> Router<B> where B: Codable 
```

#### Parameters

  - type: The type to decode the json body too.
  - encoder: The json encoder to use for encoding data.
  - decoder: The json decoder to use for decoding data.

### `jsonBody(_:encoder:decoder:)`

Parses the body as json, decoding to the appropriate type.

``` swift
public func jsonBody<B>(
    _ type: B.Type,
    encoder: JSONEncoder = .init(),
    decoder: JSONDecoder = .init()
  ) -> Router<(A, B)> where B: Codable 
```

#### Parameters

  - type: The type to decode the json body too.
  - encoder: The json encoder to use for encoding data.
  - decoder: The json decoder to use for decoding data.

### `routes(_:)`

Convenience for creating a router out of other routers.

``` swift
public static func routes(_ routes: Router...) -> Router 
```

#### Parameters

  - routers: The routers to combine to create a single router out of.
