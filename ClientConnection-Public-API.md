## Reference

|**Name**|`ClientConnection`|
|:---|:---|
|**Full Path**|`MQTTLib.ClientConnection`|
|**Super**|`Object`|
|**Implements**| n/a |

## Events

### BrokerConnected(inSessionPresentFlag As Boolean)

The broker/server and the client are connected i.e. the client can publish or subscribe to topics. If the connection was established with the `CleanSession` flag set to 0, the `inSessionPresent` parameter will be `True` if the server has a stored session state from a previous connection with the same client id. Otherwise `inSessionPresent` is `False`

### BrokerConnectionRejected(inErrorCode As Integer)

The server rejected the connection. Use the constants from `MQTTLib.OptionsCONNACK`to identify the reason of the rejection.

### Error(inMessage As String, inError As MQTTLib.Error)

An error has occurred. Use the `MQTTLib.Error` enumeration to identify the reason from the value of inError.

### ReceivedPINGRESP()

The client received a PINGRESP control packet. This is part of the keep alive connection.

### ReceivedPUBACK(inPacketID As UInt16)

### ReceivedPUBCOMP(inPacketID As UInt16)

### ReceivedPUBLISH(inPublish As MQTTLib.OptionsPUBLISH)

### ReceivedPUBREC(inPacketID As UInt16)

### ReceivedPUBREL(inPacketID As UInt16)

### ReceivedSUBACK(inSUBACKData As MQTTLib.OptionsSUBACK)

### ReceivedUNSUBACK(inPacketID As UInt16)

## Properties

### Connected As Boolean

_Read only_

This property is `True` when the client is connected to the server, `False` otherwise.

## Constructor

## Methods

### Connect()

Start the connection process to the server. When the connection is effective, the `BrokerConnected` event is triggered. If the transport connection failed or the broker rejected the connection the `BrokerConnectionRejected` is triggered. Use the `MQTTLib.OptionsCONNACK` constants to interpret the value of the parameter `inErrorCode`.

### Disconnect()

Use this method to perform a clean disconnection. The client will close __both__ MQTT and transport connections.

### NewPacketID() As UInt16

Generate an unused packet id. Using this method each time you need a packet id will avoid any conflicts with an already in use packet id.

### PingBroker()

Calling this method will send a PING Control packet to the server. If no PINGRESP if received within the allowed time out, the `Error` event will be triggered with `inError` set to `MQTTLib.Error.PINGTimedOut`.

### Publish(inOptions As MQTTLib.OptionsPUBLISH)

Use this method to publish messages.

```Xojo

// MQTTClient is a ClientConnectio control dropped in a window

Dim theMessage As New MQTTLib.OptionsPUBLISH
 		  
theMessage.Message = "Hello World"
theMessage.TopicName = "Test/World"
theMessage.QoSLevel = MQTTLib.QoS.AtLeastOnceDelivery

// Set the packet ID. You may need to store the value for further use.
Dim thePacketID As UInt16 = Self.MQTTClient.NewPacketID
theMessage.PacketID = thePacketID

// Publish the message
Self.MQTTClient.Publish theMessage
```

### SendPUBACK(inPacketID As UInt16)

### Setup(inSocketAdapter As MQTTLib.SocketAdapter, inConnectionSetup As MQTTLib.OptionsCONNECT)
  
### Subscribe(inOptions As MQTTLib.OptionsSUBSCRIBE)

### Unsubscribe(inOptions As MQTTLib.OptionsUNSUBSCRIBE)

