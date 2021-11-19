# FoundationStream

``` swift
open class FoundationStream : NSObject, WSStream, StreamDelegate  
```

## Inheritance

`NSObject`, `StreamDelegate`, [`WSStream`](https://github.com/emqx/CocoaMQTT/wiki/WSStream)

## Properties

### `delegate`

``` swift
public weak var delegate: WSStreamDelegate?
```

### `enableSOCKSProxy`

``` swift
public var enableSOCKSProxy = false
```

## Methods

### `connect(url:port:timeout:ssl:completion:)`

``` swift
public func connect(url: URL, port: Int, timeout: TimeInterval, ssl: SSLSettings, completion: @escaping ((Error?) -> Void)) 
```

### `write(data:)`

``` swift
public func write(data: Data) -> Int 
```

### `read()`

``` swift
public func read() -> Data? 
```

### `cleanup()`

``` swift
public func cleanup() 
```

### `sslTrust()`

<dl>
<dt><code>!((os(Linux) || os(watchOS)))</code></dt>
<dd>

``` swift
public func sslTrust() -> (trust: SecTrust?, domain: String?) 
```

</dd>
</dl>

### `stream(_:handle:)`

Delegate for the stream methods. Processes incoming bytes

``` swift
open func stream(_ aStream: Stream, handle eventCode: Stream.Event) 
```
