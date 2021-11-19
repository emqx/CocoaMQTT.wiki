# WebSocketDelegate

``` swift
public protocol WebSocketDelegate: class 
```

## Inheritance

`class`

## Requirements

### websocketDidConnect(socket:​)

``` swift
func websocketDidConnect(socket: WebSocketClient)
```

### websocketDidDisconnect(socket:​error:​)

``` swift
func websocketDidDisconnect(socket: WebSocketClient, error: Error?)
```

### websocketDidReceiveMessage(socket:​text:​)

``` swift
func websocketDidReceiveMessage(socket: WebSocketClient, text: String)
```

### websocketDidReceiveData(socket:​data:​)

``` swift
func websocketDidReceiveData(socket: WebSocketClient, data: Data)
```
