# MqttDecodePubRec

``` swift
public class MqttDecodePubRec: NSObject 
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

### `decodePubRec(fixedHeader:pubAckData:)`

``` swift
public func decodePubRec(fixedHeader: UInt8, pubAckData: [UInt8])
```
