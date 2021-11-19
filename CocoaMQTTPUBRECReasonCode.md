# CocoaMQTTPUBRECReasonCode

``` swift
@objc public enum CocoaMQTTPUBRECReasonCode: UInt8 
```

## Inheritance

`UInt8`

## Enumeration Cases

### `success`

``` swift
case success = 0x00
```

### `noMatchingSubscribers`

``` swift
case noMatchingSubscribers = 0x10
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

### `topicNameInvalid`

``` swift
case topicNameInvalid = 0x90
```

### `packetIdentifierInUse`

``` swift
case packetIdentifierInUse = 0x91
```

### `quotaExceeded`

``` swift
case quotaExceeded = 0x97
```

### `payloadFormatInvalid`

``` swift
case payloadFormatInvalid = 0x99
```
