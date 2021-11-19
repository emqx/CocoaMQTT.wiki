# CocoaMQTTWebSocketConnectionDelegate

``` swift
public protocol CocoaMQTTWebSocketConnectionDelegate: AnyObject 
```

## Inheritance

`AnyObject`

## Requirements

### connection(\_:​didReceive:​completionHandler:​)

``` swift
func connection(_ conn: CocoaMQTTWebSocketConnection, didReceive trust: SecTrust, completionHandler: @escaping (Bool) -> Swift.Void)
```

### connectionOpened(\_:​)

``` swift
func connectionOpened(_ conn: CocoaMQTTWebSocketConnection)
```

### connectionClosed(\_:​withError:​)

``` swift
func connectionClosed(_ conn: CocoaMQTTWebSocketConnection, withError error: Error?)
```

### connection(\_:​receivedString:​)

``` swift
func connection(_ conn: CocoaMQTTWebSocketConnection, receivedString string: String)
```

### connection(\_:​receivedData:​)

``` swift
func connection(_ conn: CocoaMQTTWebSocketConnection, receivedData data: Data)
```
