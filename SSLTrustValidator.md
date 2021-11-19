# SSLTrustValidator

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

``` swift
public protocol SSLTrustValidator 
```

</dd>
</dl>

## Requirements

### isValid(\_:​domain:​)

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

``` swift
func isValid(_ trust: SecTrust, domain: String?) -> Bool
```

</dd>
</dl>
