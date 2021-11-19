# SSLSecurity

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

``` swift
open class SSLSecurity : SSLTrustValidator 
```

</dd>
</dl>

## Inheritance

[`SSLTrustValidator`](https://github.com/emqx/CocoaMQTT/wiki/SSLTrustValidator)

## Initializers

### `init(usePublicKeys:)`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

Use certs from main app bundle

``` swift
public convenience init(usePublicKeys: Bool = false) 
```

#### Parameters

  - usePublicKeys: is to specific if the publicKeys or certificates should be used for SSL pinning validation

#### Returns

a representation security object to be used with

</dd>
</dl>

### `init(certs:usePublicKeys:)`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

Designated init

``` swift
public init(certs: [SSLCert], usePublicKeys: Bool) 
```

#### Parameters

  - certs: is the certificates or public keys to use
  - usePublicKeys: is to specific if the publicKeys or certificates should be used for SSL pinning validation

#### Returns

a representation security object to be used with

</dd>
</dl>

## Properties

### `validatedDN`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

``` swift
public var validatedDN = true 
```

</dd>
</dl>

### `validateEntireChain`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

``` swift
public var validateEntireChain = true 
```

</dd>
</dl>

## Methods

### `isValid(_:domain:)`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

Valid the trust and domain name.

``` swift
open func isValid(_ trust: SecTrust, domain: String?) -> Bool 
```

#### Parameters

  - trust: is the serverTrust to validate
  - domain: is the CN domain to validate

#### Returns

if the key was successfully validated

</dd>
</dl>

### `extractPublicKey(_:)`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

Get the public key from a certificate data

``` swift
public func extractPublicKey(_ data: Data) -> SecKey? 
```

#### Parameters

  - data: is the certificate to pull the public key from

#### Returns

a public key

</dd>
</dl>

### `extractPublicKey(_:policy:)`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

Get the public key from a certificate

``` swift
public func extractPublicKey(_ cert: SecCertificate, policy: SecPolicy) -> SecKey? 
```

#### Parameters

  - data: is the certificate to pull the public key from

#### Returns

a public key

</dd>
</dl>

### `certificateChain(_:)`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

Get the certificate chain for the trust

``` swift
public func certificateChain(_ trust: SecTrust) -> [Data] 
```

#### Parameters

  - trust: is the trust to lookup the certificate chain for

#### Returns

the certificate chain for the trust

</dd>
</dl>

### `publicKeyChain(_:)`

<dl>
<dt><code>!((os(Linux)))</code></dt>
<dd>

Get the public key chain for the trust

``` swift
public func publicKeyChain(_ trust: SecTrust) -> [SecKey] 
```

#### Parameters

  - trust: is the trust to lookup the certificate chain and extract the public keys

#### Returns

the public keys from the certifcate chain for the trust

</dd>
</dl>
