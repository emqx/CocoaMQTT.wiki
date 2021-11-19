# CocoaMQTTWebSocket.StarscreamConnection

``` swift
class StarscreamConnection: NSObject, CocoaMQTTWebSocketConnection 
```

## Inheritance

[`CocoaMQTTWebSocketConnection`](https://github.com/emqx/CocoaMQTT/wiki/CocoaMQTTWebSocketConnection), `NSObject`, [`SSLTrustValidator`](https://github.com/emqx/CocoaMQTT/wiki/SSLTrustValidator), [`WebSocketDelegate`](https://github.com/emqx/CocoaMQTT/wiki/WebSocketDelegate)

## Initializers

### `init(request:)`

``` swift
public init(request: URLRequest) 
```

## Properties

### `reference`

``` swift
public var reference: WebSocket
```

### `delegate`

``` swift
public weak var delegate: CocoaMQTTWebSocketConnectionDelegate?
```

### `queue`

``` swift
public var queue: DispatchQueue 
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

### `isValid(_:domain:)`

``` swift
public func isValid(_ trust: SecTrust, domain: String?) -> Bool 
```

### `websocketDidConnect(socket:)`

``` swift
public func websocketDidConnect(socket: WebSocketClient) 
```

### `websocketDidDisconnect(socket:error:)`

``` swift
public func websocketDidDisconnect(socket: WebSocketClient, error: Error?) 
```

### `websocketDidReceiveMessage(socket:text:)`

``` swift
public func websocketDidReceiveMessage(socket: WebSocketClient, text: String) 
```

### `websocketDidReceiveData(socket:data:)`

``` swift
public func websocketDidReceiveData(socket: WebSocketClient, data: Data) 
```
