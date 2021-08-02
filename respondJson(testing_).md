# respondJson(testing:)

Sends / encodes json data as the response type from incoming requests, finalizing the response.

``` swift
public func respondJson<A: Encodable>(
  testing: Bool = false
) -> (Conn<StatusLineOpen, A>) -> IO<Conn<ResponseEnded, Data>> 
```

# respondJson(testing:)

``` swift
public func respondJson<A: Encodable>(
  testing: Bool = false
) -> (Conn<HeadersOpen, A>) -> IO<Conn<ResponseEnded, Data>> 
```
