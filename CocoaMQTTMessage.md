# CocoaMQTTMessage

MQTT Message

``` swift
public class CocoaMQTTMessage: NSObject 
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

### `string`

Return the payload as a utf8 string if possible

``` swift
public var string: String? 
```

It will return nil if the payload is not a valid utf8 string

### `description`

``` swift
public override var description: String 
```
