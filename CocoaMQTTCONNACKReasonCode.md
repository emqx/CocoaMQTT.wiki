# CocoaMQTTCONNACKReasonCode

``` swift
@objc public enum CocoaMQTTCONNACKReasonCode: UInt8 
```

## Inheritance

`UInt8`

## Enumeration Cases

### `success`

``` swift
case success = 0x00
```

### `unspecifiedError`

``` swift
case unspecifiedError = 0x80
```

### `malformedPacket`

``` swift
case malformedPacket = 0x81
```

### `protocolError`

``` swift
case protocolError = 0x82
```

### `implementationSpecificError`

``` swift
case implementationSpecificError = 0x83
```

### `unsupportedProtocolVersion`

``` swift
case unsupportedProtocolVersion = 0x84
```

### `clientIdentifierNotValid`

``` swift
case clientIdentifierNotValid = 0x85
```

### `badUsernameOrPassword`

``` swift
case badUsernameOrPassword = 0x86
```

### `notAuthorized`

``` swift
case notAuthorized = 0x87
```

### `serverUnavailable`

``` swift
case serverUnavailable = 0x88
```

### `serverBusy`

``` swift
case serverBusy = 0x89
```

### `banned`

``` swift
case banned = 0x8A
```

### `badAuthenticationMethod`

``` swift
case badAuthenticationMethod = 0x8C
```

### `topicNameInvalid`

``` swift
case topicNameInvalid = 0x90
```

### `packetTooLarge`

``` swift
case packetTooLarge = 0x95
```

### `quotaExceeded`

``` swift
case quotaExceeded = 0x97
```

### `payloadFormatInvalid`

``` swift
case payloadFormatInvalid = 0x99
```

### `retainNotSupported`

``` swift
case retainNotSupported = 0x9A
```

### `qosNotSupported`

``` swift
case qosNotSupported = 0x9B
```

### `useAnotherServer`

``` swift
case useAnotherServer = 0x9C
```

### `serverMoved`

``` swift
case serverMoved = 0x9D
```

### `connectionRateExceeded`

``` swift
case connectionRateExceeded = 0x9F
```
