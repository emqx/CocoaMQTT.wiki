# MqttDecodeUnsubAck

``` swift
public class MqttDecodeUnsubAck: NSObject 
```

## Inheritance

`NSObject`

## Properties

### `reasonCodes`

``` swift
public var reasonCodes: [CocoaMQTTUNSUBACKReasonCode] = []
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

### `decodeUnSubAck(fixedHeader:pubAckData:)`

``` swift
public func decodeUnSubAck(fixedHeader: UInt8, pubAckData: [UInt8])
```
