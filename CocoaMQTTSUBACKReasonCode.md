# CocoaMQTTSUBACKReasonCode

``` swift
@objc public enum CocoaMQTTSUBACKReasonCode: UInt8 
```

## Inheritance

`UInt8`

## Enumeration Cases

### `grantedQoS0`

``` swift
case grantedQoS0 = 0x00
```

### `grantedQoS1`

``` swift
case grantedQoS1 = 0x01
```

### `grantedQoS2`

``` swift
case grantedQoS2 = 0x02
```

### `unspecifiedError`

``` swift
case unspecifiedError = 0x80
```

### `implementationSpecificError`

``` swift
case implementationSpecificError = 0x83
```

### `notAuthorized`

``` swift
case notAuthorized = 0x87
```

### `topicFilterInvalid`

``` swift
case topicFilterInvalid = 0x8F
```

### `packetIdentifierInUse`

``` swift
case packetIdentifierInUse = 0x91
```

### `quotaExceeded`

``` swift
case quotaExceeded = 0x97
```

### `sharedSubscriptionsNotSupported`

``` swift
case sharedSubscriptionsNotSupported = 0x9E
```

### `subscriptionIdentifiersNotSupported`

``` swift
case subscriptionIdentifiersNotSupported = 0xA1
```

### `wildcardSubscriptionsNotSupported`

``` swift
case wildcardSubscriptionsNotSupported = 0xA2
```
