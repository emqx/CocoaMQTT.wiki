# CocoaMQTTQoS

Quality of Service levels

``` swift
@objc public enum CocoaMQTTQoS: UInt8, CustomStringConvertible 
```

## Inheritance

`Comparable`, `CustomStringConvertible`, `UInt8`

## Enumeration Cases

### `qos0`

At most once delivery

``` swift
case qos0 = 0
```

### `qos1`

At least once delivery

``` swift
case qos1
```

### `qos2`

Exactly once delivery

``` swift
case qos2
```

### `FAILTURE`

\!\!\! Used SUBACK frame only

``` swift
case FAILTURE = 0x80
```

## Properties

### `description`

``` swift
public var description: String 
```

## Operators

### `<`

``` swift
public static func < (lhs: CocoaMQTTQoS, rhs: CocoaMQTTQoS) -> Bool 
```

### `<=`

``` swift
public static func <= (lhs: CocoaMQTTQoS, rhs: CocoaMQTTQoS) -> Bool 
```

### `>`

``` swift
public static func > (lhs: CocoaMQTTQoS, rhs: CocoaMQTTQoS) -> Bool 
```

### `>=`

``` swift
public static func >= (lhs: CocoaMQTTQoS, rhs: CocoaMQTTQoS) -> Bool 
```
