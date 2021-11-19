# SSLCert

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

``` swift
open class SSLCert 
```

</dd>
</dl>

## Initializers

### `init(data:)`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

Designated init for certificates

``` swift
public init(data: Data) 
```

#### Parameters

  - data: is the binary data of the certificate

#### Returns

a representation security object to be used with

</dd>
</dl>

### `init(key:)`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

Designated init for public keys

``` swift
public init(key: SecKey) 
```

#### Parameters

  - key: is the public key to be used

#### Returns

a representation security object to be used with

</dd>
</dl>
