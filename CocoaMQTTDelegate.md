# CocoaMQTTDelegate

CocoaMQTT Delegate

``` swift
@objc public protocol CocoaMQTTDelegate 
```

## Requirements

### mqtt(\_:​didConnectAck:​)

``` swift
func mqtt(_ mqtt: CocoaMQTT, didConnectAck ack: CocoaMQTTConnAck)
```

### mqtt(\_:​didPublishMessage:​id:​)

``` swift
func mqtt(_ mqtt: CocoaMQTT, didPublishMessage message: CocoaMQTTMessage, id: UInt16)
```

### mqtt(\_:​didPublishAck:​)

``` swift
func mqtt(_ mqtt: CocoaMQTT, didPublishAck id: UInt16)
```

### mqtt(\_:​didReceiveMessage:​id:​)

``` swift
func mqtt(_ mqtt: CocoaMQTT, didReceiveMessage message: CocoaMQTTMessage, id: UInt16 )
```

### mqtt(\_:​didSubscribeTopics:​failed:​)

``` swift
func mqtt(_ mqtt: CocoaMQTT, didSubscribeTopics success: NSDictionary, failed: [String])
```

### mqtt(\_:​didUnsubscribeTopics:​)

``` swift
func mqtt(_ mqtt: CocoaMQTT, didUnsubscribeTopics topics: [String])
```

### mqttDidPing(\_:​)

``` swift
func mqttDidPing(_ mqtt: CocoaMQTT)
```

### mqttDidReceivePong(\_:​)

``` swift
func mqttDidReceivePong(_ mqtt: CocoaMQTT)
```

### mqttDidDisconnect(\_:​withError:​)

``` swift
func mqttDidDisconnect(_ mqtt: CocoaMQTT, withError err: Error?)
```

## Optional Requirements

### mqtt(\_:​didReceive:​completionHandler:​)

Manually validate SSL/TLS server certificate.

``` swift
@objc optional func mqtt(_ mqtt: CocoaMQTT, didReceive trust: SecTrust, completionHandler: @escaping (Bool) -> Void)
```

This method will be called if enable  `allowUntrustCACertificate`

### mqtt(\_:​didPublishComplete:​)

``` swift
@objc optional func mqtt(_ mqtt: CocoaMQTT, didPublishComplete id: UInt16)
```

### mqtt(\_:​didStateChangeTo:​)

``` swift
@objc optional func mqtt(_ mqtt: CocoaMQTT, didStateChangeTo state: CocoaMQTTConnState)
```
