# WSStream

``` swift
public protocol WSStream 
```

## Requirements

### delegate

``` swift
var delegate: WSStreamDelegate? 
```

### connect(url:​port:​timeout:​ssl:​completion:​)

``` swift
func connect(url: URL, port: Int, timeout: TimeInterval, ssl: SSLSettings, completion: @escaping ((Error?) -> Void))
```

### write(data:​)

``` swift
func write(data: Data) -> Int
```

### read()

``` swift
func read() -> Data?
```

### cleanup()

``` swift
func cleanup()
```

### sslTrust()

<dl>
<dt><code>!((os(Linux) || os(watchOS)))</code></dt>
<dd>

``` swift
func sslTrust() -> (trust: SecTrust?, domain: String?)
```

</dd>
</dl>
