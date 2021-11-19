# CocoaMQTT5Message

MQTT Message

``` swift
public class CocoaMQTT5Message: NSObject 
```

## Inheritance

`NSObject`

## Initializers

### `init(topic:string:qos:retained:)`

``` swift
public init(topic: String, string: String, qos: CocoaMQTTQoS = .qos1, retained: Bool = false) 
```

### `init(topic:payload:qos:retained:)`

``` swift
public init(topic: String, payload: [UInt8], qos: CocoaMQTTQoS = .qos1, retained: Bool = false) 
```

## Properties

### `qos`

``` swift
public var qos = CocoaMQTTQoS.qos1
```

### `topic`

``` swift
public var topic: String
```

### `payload`

``` swift
public var payload: [UInt8]
```

### `retained`

``` swift
public var retained = false
```

### `duplicated`

The `duplicated` property show that this message maybe has be received before

``` swift
public var duplicated = false
```

> 

### `isUTF8EncodedData`

3.1.3.2.3 Payload Format Indicator

``` swift
public var isUTF8EncodedData: Bool = true
```

### `willDelayInterval`

3.1.3.2.2 Will Delay Interval

``` swift
public var willDelayInterval: UInt32? = 0
```

### `willExpiryInterval`

3.1.3.2.4 Message Expiry Interval

``` swift
public var willExpiryInterval: UInt32? = 0
```

### `contentType`

3.1.3.2.5 Content Type

``` swift
public var contentType: String?
```

### `willResponseTopic`

3.1.3.2.6 Response Topic

``` swift
public var willResponseTopic: String?
```

### `willCorrelationData`

3.1.3.2.7 Correlation Data

``` swift
public var willCorrelationData: [UInt8]?
```

### `willUserProperty`

3.1.3.2.8 User Property

``` swift
public var willUserProperty: [String: String]?
```

### `string`

Return the payload as a utf8 string if possible

``` swift
public var string: String? 
```

It will return nil if the payload is not a valid utf8 string

### `properties`

``` swift
public var properties: [UInt8] 
```

### `description`

``` swift
public override var description: String 
```
