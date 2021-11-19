# MqttDecodePubRel

``` swift
public class MqttDecodePubRel: NSObject 
```

## Inheritance

`NSObject`

## Properties

### `reasonCode`

``` swift
public var reasonCode: CocoaMQTTPUBRELReasonCode?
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

### `decodePubRel(fixedHeader:pubAckData:)`

``` swift
public func decodePubRel(fixedHeader: UInt8, pubAckData: [UInt8])
```
