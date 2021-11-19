# WebSocketAdvancedDelegate

``` swift
public protocol WebSocketAdvancedDelegate: class 
```

## Inheritance

`class`

## Requirements

### websocketDidConnect(socket:​)

``` swift
func websocketDidConnect(socket: WebSocket)
```

### websocketDidDisconnect(socket:​error:​)

``` swift
func websocketDidDisconnect(socket: WebSocket, error: Error?)
```

### websocketDidReceiveMessage(socket:​text:​response:​)

``` swift
func websocketDidReceiveMessage(socket: WebSocket, text: String, response: WebSocket.WSResponse)
```

### websocketDidReceiveData(socket:​data:​response:​)

``` swift
func websocketDidReceiveData(socket: WebSocket, data: Data, response: WebSocket.WSResponse)
```

### websocketHttpUpgrade(socket:​request:​)

``` swift
func websocketHttpUpgrade(socket: WebSocket, request: String)
```

### websocketHttpUpgrade(socket:​response:​)

``` swift
func websocketHttpUpgrade(socket: WebSocket, response: String)
```
