# MqttDecodePubComp

``` swift
public class MqttDecodePubComp: NSObject 
```

## Inheritance

`NSObject`

## Properties

### `reasonCode`

``` swift
public var reasonCode: CocoaMQTTPUBCOMPReasonCode?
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

### `decodePubComp(fixedHeader:pubAckData:)`

``` swift
public func decodePubComp(fixedHeader: UInt8, pubAckData: [UInt8])
```
