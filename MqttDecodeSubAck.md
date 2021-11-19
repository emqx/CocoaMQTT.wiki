# MqttDecodeSubAck

``` swift
public class MqttDecodeSubAck: NSObject 
```

## Inheritance

`NSObject`

## Properties

### `reasonCodes`

``` swift
public var reasonCodes: [CocoaMQTTSUBACKReasonCode] = []
```

### `msgid`

``` swift
public var msgid: UInt16 = 0
```

### `reasonString`

``` swift
public var reasonString: String?
```

### `userProperty`

``` swift
public var userProperty: [String: String]?
```

## Methods

### `decodeSubAck(fixedHeader:pubAckData:)`

``` swift
public func decodeSubAck(fixedHeader: UInt8, pubAckData: [UInt8])
```
