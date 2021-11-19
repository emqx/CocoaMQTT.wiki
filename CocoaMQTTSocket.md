# CocoaMQTTSocket

``` swift
public class CocoaMQTTSocket: NSObject 
```

## Inheritance

[`CocoaMQTTSocketProtocol`](https://github.com/emqx/CocoaMQTT/wiki/CocoaMQTTSocketProtocol), `GCDAsyncSocketDelegate`, `NSObject`

## Initializers

### `init()`

``` swift
public override init() 
```

## Properties

### `backgroundOnSocket`

``` swift
public var backgroundOnSocket = true
```

### `enableSSL`

``` swift
public var enableSSL = false
```

### `sslSettings`

``` swift
public var sslSettings: [String: NSObject]?
```

### `allowUntrustCACertificate`

Allow self-signed ca certificate.

``` swift
public var allowUntrustCACertificate = false
```

Default is false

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

### `socket(_:didConnectToHost:port:)`

``` swift
public func socket(_ sock: GCDAsyncSocket, didConnectToHost host: String, port: UInt16) 
```

### `socket(_:didReceive:completionHandler:)`

``` swift
public func socket(_ sock: GCDAsyncSocket, didReceive trust: SecTrust, completionHandler: @escaping (Bool) -> Swift.Void) 
```

### `socketDidSecure(_:)`

``` swift
public func socketDidSecure(_ sock: GCDAsyncSocket) 
```

### `socket(_:didWriteDataWithTag:)`

``` swift
public func socket(_ sock: GCDAsyncSocket, didWriteDataWithTag tag: Int) 
```

### `socket(_:didRead:withTag:)`

``` swift
public func socket(_ sock: GCDAsyncSocket, didRead data: Data, withTag tag: Int) 
```

### `socketDidDisconnect(_:withError:)`

``` swift
public func socketDidDisconnect(_ sock: GCDAsyncSocket, withError err: Error?) 
```
