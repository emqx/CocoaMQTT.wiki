# CocoaMQTTSocketDelegate

``` swift
public protocol CocoaMQTTSocketDelegate: AnyObject 
```

## Inheritance

`AnyObject`

## Requirements

### socketConnected(\_:​)

``` swift
func socketConnected(_ socket: CocoaMQTTSocketProtocol)
```

### socket(\_:​didReceive:​completionHandler:​)

``` swift
func socket(_ socket: CocoaMQTTSocketProtocol, didReceive trust: SecTrust, completionHandler: @escaping (Bool) -> Swift.Void)
```

### socket(\_:​didWriteDataWithTag:​)

``` swift
func socket(_ socket: CocoaMQTTSocketProtocol, didWriteDataWithTag tag: Int)
```

### socket(\_:​didRead:​withTag:​)

``` swift
func socket(_ socket: CocoaMQTTSocketProtocol, didRead data: Data, withTag tag: Int)
```

### socketDidDisconnect(\_:​withError:​)

``` swift
func socketDidDisconnect(_ socket: CocoaMQTTSocketProtocol, withError err: Error?)
```
