# CocoaMQTT5

MQTT Client

``` swift
public class CocoaMQTT5: NSObject, CocoaMQTT5Client 
```

> 

## Inheritance

[`CocoaMQTT5Client`](https://github.com/emqx/CocoaMQTT/wiki/CocoaMQTT5Client), [`CocoaMQTTDeliverProtocol`](https://github.com/emqx/CocoaMQTT/wiki/CocoaMQTTDeliverProtocol), [`CocoaMQTTReaderDelegate`](https://github.com/emqx/CocoaMQTT/wiki/CocoaMQTTReaderDelegate), [`CocoaMQTTSocketDelegate`](https://github.com/emqx/CocoaMQTT/wiki/CocoaMQTTSocketDelegate), `NSObject`

## Initializers

### `init(clientID:host:port:socket:)`

Initial client object

``` swift
public init(clientID: String, host: String = "localhost", port: UInt16 = 1883, socket: CocoaMQTTSocketProtocol = CocoaMQTTSocket()) 
```

#### Parameters

  - clientID: Client Identifier
  - host: The MQTT broker host domain or IP address. Default is "localhost"
  - port: The MQTT service port of host. Default is 1883

## Properties

### `delegate`

``` swift
public weak var delegate: CocoaMQTT5Delegate?
```

### `host`

``` swift
public var host = "localhost"
```

### `port`

``` swift
public var port: UInt16 = 1883
```

### `clientID`

``` swift
public var clientID: String
```

### `username`

``` swift
public var username: String?
```

### `password`

``` swift
public var password: String?
```

### `cleanSession`

Clean Session flag. Default is true

``` swift
public var cleanSession = true
```

> 

### `willMessage`

Setup a **Last Will Message** to client before connecting to broker

``` swift
public var willMessage: CocoaMQTT5Message?
```

### `backgroundOnSocket`

Enable backgounding socket if running on iOS platform. Default is true

``` swift
public var backgroundOnSocket: Bool 
```

> 

### `delegateQueue`

Delegate Executed queue. Default is `DispatchQueue.main`

``` swift
public var delegateQueue = DispatchQueue.main
```

The delegate/closure callback function will be committed asynchronously to it

### `connState`

``` swift
public var connState = CocoaMQTTConnState.disconnected 
```

### `deliverTimeout`

Re-deliver the un-acked messages

``` swift
public var deliverTimeout: Double 
```

### `messageQueueSize`

Message queue size. default 1000

``` swift
public var messageQueueSize: UInt 
```

The new publishing messages of Qos1/Qos2 will be drop, if the queue is full

### `inflightWindowSize`

In-flight window size. default 10

``` swift
public var inflightWindowSize: UInt 
```

### `keepAlive`

Keep alive time interval

``` swift
public var keepAlive: UInt16 = 60
```

### `autoReconnect`

Enable auto-reconnect mechanism

``` swift
public var autoReconnect = false
```

### `autoReconnectTimeInterval`

Reconnect time interval

``` swift
public var autoReconnectTimeInterval: UInt16 = 1 
```

> 

### `maxAutoReconnectTimeInterval`

Maximum auto reconnect time interval

``` swift
public var maxAutoReconnectTimeInterval: UInt16 = 128 
```

The timer starts from `autoReconnectTimeInterval` second and grows exponentially until this value
After that, it uses this value for subsequent requests.

### `connectProperties`

3.1.2.11 CONNECT Properties

``` swift
public var connectProperties: MqttConnectProperties?
```

### `authProperties`

3.15.2.2 AUTH Properties

``` swift
public var authProperties: MqttAuthProperties?
```

### `logLevel`

Console log level

``` swift
public var logLevel: CocoaMQTTLoggerLevel 
```

### `enableSSL`

Enable SSL connection

``` swift
public var enableSSL: Bool 
```

### `sslSettings`

``` swift
public var sslSettings: [String: NSObject]? 
```

### `allowUntrustCACertificate`

Allow self-signed ca certificate.

``` swift
public var allowUntrustCACertificate: Bool 
```

Default is false

### `subscriptions`

The subscribed topics in current communication

``` swift
public var subscriptions: [String: CocoaMQTTQoS] = [:]
```

### `didConnectAck`

``` swift
public var didConnectAck: (CocoaMQTT5, CocoaMQTTCONNACKReasonCode, MqttDecodeConnAck) -> Void 
```

### `didPublishMessage`

``` swift
public var didPublishMessage: (CocoaMQTT5, CocoaMQTT5Message, UInt16) -> Void 
```

### `didPublishAck`

``` swift
public var didPublishAck: (CocoaMQTT5, UInt16, MqttDecodePubAck) -> Void 
```

### `didPublishRec`

``` swift
public var didPublishRec: (CocoaMQTT5, UInt16, MqttDecodePubRec) -> Void 
```

### `didReceiveMessage`

``` swift
public var didReceiveMessage: (CocoaMQTT5, CocoaMQTT5Message, UInt16, MqttDecodePublish) -> Void 
```

### `didSubscribeTopics`

``` swift
public var didSubscribeTopics: (CocoaMQTT5, NSDictionary, [String], MqttDecodeSubAck) -> Void 
```

### `didUnsubscribeTopics`

``` swift
public var didUnsubscribeTopics: (CocoaMQTT5, [String], MqttDecodeUnsubAck) -> Void 
```

### `didPing`

``` swift
public var didPing: (CocoaMQTT5) -> Void 
```

### `didReceivePong`

``` swift
public var didReceivePong: (CocoaMQTT5) -> Void 
```

### `didDisconnect`

``` swift
public var didDisconnect: (CocoaMQTT5, Error?) -> Void 
```

### `didDisconnectReasonCode`

``` swift
public var didDisconnectReasonCode: (CocoaMQTT5, CocoaMQTTDISCONNECTReasonCode) -> Void 
```

### `didAuthReasonCode`

``` swift
public var didAuthReasonCode: (CocoaMQTT5, CocoaMQTTAUTHReasonCode) -> Void 
```

### `didReceiveTrust`

``` swift
public var didReceiveTrust: (CocoaMQTT5, SecTrust, @escaping (Bool) -> Swift.Void) -> Void 
```

### `didCompletePublish`

``` swift
public var didCompletePublish: (CocoaMQTT5, UInt16, MqttDecodePubComp) -> Void 
```

### `didChangeState`

``` swift
public var didChangeState: (CocoaMQTT5, CocoaMQTTConnState) -> Void 
```

## Methods

### `connect()`

Connect to MQTT broker

``` swift
public func connect() -> Bool 
```

#### Returns

  - Bool:​ It indicates whether successfully calling socket connect function.
    Not yet established correct MQTT session

### `connect(timeout:)`

Connect to MQTT broker

``` swift
public func connect(timeout: TimeInterval) -> Bool 
```

#### Parameters

  - timeout: Connect timeout

#### Returns

  - Bool:​ It indicates whether successfully calling socket connect function.
    Not yet established correct MQTT session

### `disconnect()`

Send a DISCONNECT packet to the broker then close the connection

``` swift
public func disconnect() 
```

> 

### `disconnect(reasonCode:userProperties:)`

``` swift
public func disconnect(reasonCode : CocoaMQTTDISCONNECTReasonCode,userProperties : [String: String] ) 
```

### `ping()`

Send a PING request to broker

``` swift
public func ping() 
```

### `publish(_:withString:qos:DUP:retained:properties:)`

Publish a message to broker

``` swift
@discardableResult
    public func publish(_ topic: String, withString string: String, qos: CocoaMQTTQoS = .qos1, DUP: Bool = false
                        , retained: Bool = false, properties: MqttPublishProperties) -> Int 
```

#### Parameters

  - topic: Topic Name. It can not contain '\#', '+' wildcards
  - string: Payload string
  - qos: Qos. Default is Qos1
  - retained: Retained flag. Mark this message is a retained message. default is false

#### Returns

  - 0 will be returned, if the message's qos is qos0
  - 1-65535 will be returned, if the messages's qos is qos1/qos2
  - \-1 will be returned, if the messages queue is full

### `publish(_:DUP:retained:properties:)`

Publish a message to broker

``` swift
@discardableResult
    public func publish(_ message: CocoaMQTT5Message, DUP: Bool = false, retained: Bool = false, properties: MqttPublishProperties) -> Int 
```

#### Parameters

  - message: Message

### `subscribe(_:qos:)`

Subscribe a `<Topic Name>/<Topic Filter>`

``` swift
public func subscribe(_ topic: String, qos: CocoaMQTTQoS = .qos1) 
```

#### Parameters

  - topic: Topic Name or Topic Filter
  - qos: Qos. Default is qos1

### `subscribe(_:)`

Subscribe a lists of topics

``` swift
public func subscribe(_ topics: [MqttSubscription]) 
```

#### Parameters

  - topics: A list of tuples presented by `(<Topic Names>/<Topic Filters>, Qos)`

### `unsubscribe(_:)`

Unsubscribe a Topic

``` swift
public func unsubscribe(_ topic: String) 
```

#### Parameters

  - topic: A Topic Name or Topic Filter

### `unsubscribe(_:)`

Unsubscribe a list of topics

``` swift
public func unsubscribe(_ topics: [MqttSubscription]) 
```

#### Parameters

  - topics: A list of `<Topic Names>/<Topic Filters>`

### `auth(reasonCode:authProperties:)`

Authentication exchange

``` swift
public func auth(reasonCode : CocoaMQTTAUTHReasonCode,authProperties : MqttAuthProperties) 
```

### `socketConnected(_:)`

``` swift
public func socketConnected(_ socket: CocoaMQTTSocketProtocol) 
```

### `socket(_:didReceive:completionHandler:)`

``` swift
public func socket(_ socket: CocoaMQTTSocketProtocol,
                       didReceive trust: SecTrust,
                       completionHandler: @escaping (Bool) -> Swift.Void) 
```

### `socketDidSecure(_:)`

``` swift
public func socketDidSecure(_ sock: GCDAsyncSocket) 
```

### `socket(_:didWriteDataWithTag:)`

``` swift
public func socket(_ socket: CocoaMQTTSocketProtocol, didWriteDataWithTag tag: Int) 
```

### `socket(_:didRead:withTag:)`

``` swift
public func socket(_ socket: CocoaMQTTSocketProtocol, didRead data: Data, withTag tag: Int) 
```

### `socketDidDisconnect(_:withError:)`

``` swift
public func socketDidDisconnect(_ socket: CocoaMQTTSocketProtocol, withError err: Error?) 
```
