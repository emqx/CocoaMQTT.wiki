# MqttSubscription

3.8.3.1 Subscription Options

``` swift
public class MqttSubscription 
```

## Initializers

### `init(topic:)`

``` swift
public init(topic: String) 
```

## Properties

### `topic`

``` swift
public var topic: String
```

### `qos`

``` swift
public var qos = CocoaMQTTQoS.qos1
```

### `noLocal`

``` swift
public var noLocal: Bool = false
```

### `retainAsPublished`

``` swift
public var retainAsPublished: Bool = false
```

### `retainHandling`

``` swift
public var retainHandling: CocoaRetainHandlingOption
```

### `subscriptionOptions`

``` swift
public var subscriptionOptions: Bool = false
```
