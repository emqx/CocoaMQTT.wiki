# SSLSettings

``` swift
public struct SSLSettings 
```

## Properties

### `useSSL`

``` swift
public let useSSL: Bool
```

### `disableCertValidation`

``` swift
public let disableCertValidation: Bool
```

### `overrideTrustHostname`

``` swift
public var overrideTrustHostname: Bool
```

### `desiredTrustHostname`

``` swift
public var desiredTrustHostname: String?
```

### `sslClientCertificate`

``` swift
public let sslClientCertificate: SSLClientCertificate?
```

### `cipherSuites`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

``` swift
public let cipherSuites: [SSLCipherSuite]?
```

</dd>
</dl>
