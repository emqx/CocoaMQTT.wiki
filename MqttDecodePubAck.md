# MqttDecodePubAck

``` swift
public class MqttDecodePubAck: NSObject 
```

## Inheritance

`NSObject`

## Properties

### `reasonCode`

``` swift
public var reasonCode: CocoaMQTTPUBACKReasonCode?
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

### `decodePubAck(fixedHeader:pubAckData:)`

``` swift
public func decodePubAck(fixedHeader: UInt8, pubAckData: [UInt8])
```
