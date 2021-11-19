# CocoaMQTTDISCONNECTReasonCode

``` swift
@objc public enum CocoaMQTTDISCONNECTReasonCode: UInt8 
```

## Inheritance

`UInt8`

## Enumeration Cases

### `normalDisconnection`

``` swift
case normalDisconnection = 0x00
```

### `disconnectWithWillMessage`

``` swift
case disconnectWithWillMessage = 0x04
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

### `notAuthorized`

``` swift
case notAuthorized = 0x87
```

### `serverBusy`

``` swift
case serverBusy = 0x89
```

### `serverShuttingDown`

``` swift
case serverShuttingDown = 0x8B
```

### `keepAliveTimeout`

``` swift
case keepAliveTimeout = 0x8D
```

### `sessionTakenOver`

``` swift
case sessionTakenOver = 0x8E
```

### `topicFilterInvalid`

``` swift
case topicFilterInvalid = 0x8F
```

### `topicNameInvalid`

``` swift
case topicNameInvalid = 0x90
```

### `receiveMaximumExceeded`

``` swift
case receiveMaximumExceeded = 0x93
```

### `topicAliasInvalid`

``` swift
case topicAliasInvalid = 0x94
```

### `packetTooLarge`

``` swift
case packetTooLarge = 0x95
```

### `messageRateTooHigh`

``` swift
case messageRateTooHigh = 0x96
```

### `quotaExceeded`

``` swift
case quotaExceeded = 0x97
```

### `administrativeAction`

``` swift
case administrativeAction = 0x98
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

### `sharedSubscriptionsNotSupported`

``` swift
case sharedSubscriptionsNotSupported = 0x9E
```

### `connectionRateExceeded`

``` swift
case connectionRateExceeded = 0x9F
```

### `maximumConnectTime`

``` swift
case maximumConnectTime = 0xA0
```

### `subscriptionIdentifiersNotSupported`

``` swift
case subscriptionIdentifiersNotSupported = 0xA1
```

### `wildcardSubscriptionsNotSupported`

``` swift
case wildcardSubscriptionsNotSupported = 0xA2
```
