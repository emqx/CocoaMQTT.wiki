# MqttDecodeConnAck

``` swift
public class MqttDecodeConnAck: NSObject 
```

## Inheritance

`NSObject`

## Properties

### `propertyLength`

``` swift
public var propertyLength: Int?
```

### `sessionExpiryInterval`

``` swift
public var sessionExpiryInterval: UInt32?
```

### `receiveMaximum`

``` swift
public var receiveMaximum: UInt16?
```

### `maximumQoS`

``` swift
public var maximumQoS: CocoaMQTTQoS?
```

### `retainAvailable`

``` swift
public var retainAvailable: Bool?
```

### `maximumPacketSize`

``` swift
public var maximumPacketSize: UInt32?
```

### `assignedClientIdentifier`

``` swift
public var assignedClientIdentifier: String?
```

### `topicAliasMaximum`

``` swift
public var topicAliasMaximum: UInt16?
```

### `reasonString`

``` swift
public var reasonString: String?
```

### `userProperty`

``` swift
public var userProperty: [String: String]?
```

### `wildcardSubscriptionAvailable`

``` swift
public var wildcardSubscriptionAvailable: Bool?
```

### `subscriptionIdentifiersAvailable`

``` swift
public var subscriptionIdentifiersAvailable: Bool?
```

### `sharedSubscriptionAvailable`

``` swift
public var sharedSubscriptionAvailable: Bool?
```

### `serverKeepAlive`

``` swift
public var serverKeepAlive: UInt16?
```

### `responseInformation`

``` swift
public var responseInformation: String?
```

### `serverReference`

``` swift
public var serverReference: String?
```

### `authenticationMethod`

``` swift
public var authenticationMethod: String?
```

### `authenticationData`

``` swift
public var authenticationData 
```

## Methods

### `properties(connackData:)`

``` swift
public func properties(connackData: [UInt8])
```
