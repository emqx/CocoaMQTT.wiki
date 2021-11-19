# CocoaMQTTSocketProtocol

``` swift
public protocol CocoaMQTTSocketProtocol 
```

## Requirements

### enableSSL

``` swift
var enableSSL: Bool 
```

### setDelegate(\_:​delegateQueue:​)

``` swift
func setDelegate(_ theDelegate: CocoaMQTTSocketDelegate?, delegateQueue: DispatchQueue?)
```

### connect(toHost:​onPort:​)

``` swift
func connect(toHost host: String, onPort port: UInt16) throws
```

### connect(toHost:​onPort:​withTimeout:​)

``` swift
func connect(toHost host: String, onPort port: UInt16, withTimeout timeout: TimeInterval) throws
```

### disconnect()

``` swift
func disconnect()
```

### readData(toLength:​withTimeout:​tag:​)

``` swift
func readData(toLength length: UInt, withTimeout timeout: TimeInterval, tag: Int)
```

### write(\_:​withTimeout:​tag:​)

``` swift
func write(_ data: Data, withTimeout timeout: TimeInterval, tag: Int)
```
