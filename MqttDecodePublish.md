# MqttDecodePublish

``` swift
public class MqttDecodePublish: NSObject 
```

## Inheritance

`NSObject`

## Properties

### `propertyLength`

``` swift
public var propertyLength: Int?
```

### `payloadFormatIndicator`

``` swift
public var payloadFormatIndicator: PayloadFormatIndicator?
```

### `messageExpiryInterval`

``` swift
public var messageExpiryInterval: UInt32?
```

### `topicAlias`

``` swift
public var topicAlias: UInt16?
```

### `responseTopic`

``` swift
public var responseTopic: String?
```

### `correlationData`

``` swift
public var correlationData: [UInt8]?
```

### `userProperty`

``` swift
public var userProperty: [String: String]?
```

### `subscriptionIdentifier`

``` swift
public var subscriptionIdentifier: Int = 0
```

### `contentType`

``` swift
public var contentType: String?
```

### `topic`

``` swift
public var topic: String = ""
```

### `packetIdentifier`

``` swift
public var packetIdentifier: UInt16?
```

## Methods

### `decodePublish(fixedHeader:publishData:)`

``` swift
public func decodePublish(fixedHeader: UInt8, publishData: [UInt8])
```
