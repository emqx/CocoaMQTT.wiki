# CocoaMQTTWebSocketConnection

``` swift
public protocol CocoaMQTTWebSocketConnection: NSObjectProtocol 
```

## Inheritance

`NSObjectProtocol`

## Requirements

### delegate

``` swift
var delegate: CocoaMQTTWebSocketConnectionDelegate? 
```

### queue

``` swift
var queue: DispatchQueue 
```

### connect()

``` swift
func connect()
```

### disconnect()

``` swift
func disconnect()
```

### write(data:​handler:​)

``` swift
func write(data: Data, handler: @escaping (Error?) -> Void)
```
