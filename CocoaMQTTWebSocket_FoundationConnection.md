# CocoaMQTTWebSocket.FoundationConnection

``` swift
class FoundationConnection: NSObject, CocoaMQTTWebSocketConnection 
```

## Inheritance

[`CocoaMQTTWebSocketConnection`](https://github.com/emqx/CocoaMQTT/wiki/CocoaMQTTWebSocketConnection), `NSObject`, `URLSessionWebSocketDelegate`

## Initializers

### `init(url:config:)`

``` swift
public init(url: URL, config: URLSessionConfiguration) 
```

## Properties

### `delegate`

``` swift
public weak var delegate: CocoaMQTTWebSocketConnectionDelegate?
```

### `queue`

``` swift
public lazy var queue 
```

### `session`

``` swift
var session: URLSession?
```

### `task`

``` swift
var task: URLSessionWebSocketTask?
```

## Methods

### `connect()`

``` swift
public func connect() 
```

### `disconnect()`

``` swift
public func disconnect() 
```

### `write(data:handler:)`

``` swift
public func write(data: Data, handler: @escaping (Error?) -> Void) 
```

### `scheduleRead()`

``` swift
func scheduleRead() 
```

### `urlSession(_:task:didReceive:completionHandler:)`

``` swift
public func urlSession(_ session: URLSession, task: URLSessionTask, didReceive challenge: URLAuthenticationChallenge, completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void) 
```

### `urlSession(_:webSocketTask:didOpenWithProtocol:)`

``` swift
public func urlSession(_ session: URLSession, webSocketTask: URLSessionWebSocketTask, didOpenWithProtocol protocol: String?) 
```

### `urlSession(_:webSocketTask:didCloseWith:reason:)`

``` swift
public func urlSession(_ session: URLSession, webSocketTask: URLSessionWebSocketTask, didCloseWith closeCode: URLSessionWebSocketTask.CloseCode, reason: Data?) 
```
