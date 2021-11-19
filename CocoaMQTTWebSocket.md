# CocoaMQTTWebSocket

``` swift
public class CocoaMQTTWebSocket: CocoaMQTTSocketProtocol 
```

## Inheritance

[`CocoaMQTTSocketProtocol`](https://github.com/emqx/CocoaMQTT/wiki/CocoaMQTTSocketProtocol), [`CocoaMQTTWebSocketConnectionDelegate`](https://github.com/emqx/CocoaMQTT/wiki/CocoaMQTTWebSocketConnectionDelegate)

## Nested Type Aliases

### `ConnectionBuilder`

``` swift
public typealias ConnectionBuilder = CocoaMQTTWebSocketConnectionBuilder
```

## Initializers

### `init(uri:builder:)`

``` swift
public init(uri: String = "", builder: ConnectionBuilder = CocoaMQTTWebSocket.DefaultConnectionBuilder()) 
```

## Properties

### `enableSSL`

``` swift
public var enableSSL = false
```

### `headers`

``` swift
public var headers: [String: String] = [:]
```

## Methods

### `setDelegate(_:delegateQueue:)`

``` swift
public func setDelegate(_ theDelegate: CocoaMQTTSocketDelegate?, delegateQueue: DispatchQueue?) 
```

### `connect(toHost:onPort:)`

``` swift
public func connect(toHost host: String, onPort port: UInt16) throws 
```

### `connect(toHost:onPort:withTimeout:)`

``` swift
public func connect(toHost host: String, onPort port: UInt16, withTimeout timeout: TimeInterval) throws 
```

### `disconnect()`

``` swift
public func disconnect() 
```

### `readData(toLength:withTimeout:tag:)`

``` swift
public func readData(toLength length: UInt, withTimeout timeout: TimeInterval, tag: Int) 
```

### `write(_:withTimeout:tag:)`

``` swift
public func write(_ data: Data, withTimeout timeout: TimeInterval, tag: Int) 
```

### `connection(_:didReceive:completionHandler:)`

``` swift
public func connection(_ conn: CocoaMQTTWebSocketConnection, didReceive trust: SecTrust, completionHandler: @escaping (Bool) -> Swift.Void) 
```

### `connectionOpened(_:)`

``` swift
public func connectionOpened(_ conn: CocoaMQTTWebSocketConnection) 
```

### `connectionClosed(_:withError:)`

``` swift
public func connectionClosed(_ conn: CocoaMQTTWebSocketConnection, withError error: Error?) 
```

### `connection(_:receivedString:)`

``` swift
public func connection(_ conn: CocoaMQTTWebSocketConnection, receivedString string: String) 
```

### `connection(_:receivedData:)`

``` swift
public func connection(_ conn: CocoaMQTTWebSocketConnection, receivedData data: Data) 
```
