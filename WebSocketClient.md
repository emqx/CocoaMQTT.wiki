# WebSocketClient

``` swift
public protocol WebSocketClient: class 
```

## Inheritance

`class`

## Default Implementations

### `write(string:)`

``` swift
public func write(string: String) 
```

### `write(data:)`

``` swift
public func write(data: Data) 
```

### `write(ping:)`

``` swift
public func write(ping: Data) 
```

### `write(pong:)`

``` swift
public func write(pong: Data) 
```

### `disconnect()`

``` swift
public func disconnect() 
```

## Requirements

### delegate

``` swift
var delegate: WebSocketDelegate? 
```

### pongDelegate

``` swift
var pongDelegate: WebSocketPongDelegate? 
```

### disableSSLCertValidation

``` swift
var disableSSLCertValidation: Bool 
```

### overrideTrustHostname

``` swift
var overrideTrustHostname: Bool 
```

### desiredTrustHostname

``` swift
var desiredTrustHostname: String? 
```

### sslClientCertificate

``` swift
var sslClientCertificate: SSLClientCertificate? 
```

### security

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

``` swift
var security: SSLTrustValidator? 
```

</dd>
</dl>

### enabledSSLCipherSuites

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

``` swift
var enabledSSLCipherSuites: [SSLCipherSuite]? 
```

</dd>
</dl>

### isConnected

``` swift
var isConnected: Bool 
```

### connect()

``` swift
func connect()
```

### disconnect(forceTimeout:​closeCode:​)

``` swift
func disconnect(forceTimeout: TimeInterval?, closeCode: UInt16)
```

### write(string:​completion:​)

``` swift
func write(string: String, completion: (() -> ())?)
```

### write(data:​completion:​)

``` swift
func write(data: Data, completion: (() -> ())?)
```

### write(ping:​completion:​)

``` swift
func write(ping: Data, completion: (() -> ())?)
```

### write(pong:​completion:​)

``` swift
func write(pong: Data, completion: (() -> ())?)
```
