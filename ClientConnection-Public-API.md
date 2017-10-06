## Reference

|**Name**|__ClientConnection__|
|:---|:---|
|**Full Path**|__MQTTLib.ClientConnection__|
|**Super**|__Object__|
|**Implements**| n/a |

## Events

### BrokerConnected(inSessionPresentFlag As Boolean)

The broker/server and the client are connected i.e. the client can publish or subscribe to topics. If the connection was established with the __CleanSession__ flag set to 0, the __inSessionPresent__ parameter will be __True__ if the server has a stored session state from a previous connection with the same client id. Otherwise __inSessionPresent__ is __False__

### BrokerConnectionRejected(inErrorCode As Integer)

The server rejected the connection. Use the constants from __MQTTLib.OptionsCONNACK__ to identify the reason of the rejection.

### Error(inMessage As String, inError As MQTTLib.Error)

An error has occurred. Use the __MQTTLib.Error__ enumeration to identify the reason from the value of inError.

### ReceivedPINGRESP()

The client received a PINGRESP control packet. This is part of the keep alive connection.

### ReceivedPUBACK(inPacketID As UInt16)

The PUBACK control packet is sent by the server to acknowledge the reception of a PUBLISH control packet sent with the At Least Once Delivery QoS. There is no further process needed.

### ReceivedPUBCOMP(inPacketID As UInt16)

The PUBCOMP is the last control packet sent when using the Exactly Once Delivery QoS. It means that the entire transaction went well and is now over.

### ReceivedPUBLISH(inPublish As MQTTLib.OptionsPUBLISH) As Boolean

The server sent a PUBLISH control packet. The message topic, QoS and content are provided by inPublish's properties. Return __True__ if you want to handle the QoS flow by yourself. 

### ReceivedPUBREC(inPacketID As UInt16) As Boolean

_Part of the Exactly Once Delivery QoS flow_

The server sent a PUBLISH control packet. The message topic, QoS and content are provided by inPublish properties. Return __True__ if you want to handle the QoS flow by yourself. 

### ReceivedPUBREL(inPacketID As UInt16) As Boolean

### ReceivedSUBACK(inSUBACKData As MQTTLib.OptionsSUBACK)

### ReceivedUNSUBACK(inPacketID As UInt16)

## Properties

### Connected As Boolean

_Read only_

This property is __True__ when the client is connected to the server, __False__ otherwise.

## Constructor

## Methods

### Connect()

Start the connection process to the server. When the connection is effective, the __BrokerConnected__ event is triggered. If the transport connection failed or the broker rejected the connection the __BrokerConnectionRejected__ is triggered. Use the __MQTTLib.OptionsCONNACK__ constants to interpret the value of the parameter __inErrorCode__.

### Disconnect()

Use this method to perform a clean disconnection. The client will close __both__ MQTT and transport connections.

### NewPacketID() As UInt16

Generate an unused packet id. Using this method each time you need a packet id will avoid any conflicts with an already in use packet id.

### PingBroker()

Calling this method will send a PING Control packet to the server. If no PINGRESP if received within the allowed time out, the __Error__ event will be triggered with __inError__ set to __MQTTLib.Error.PINGTimedOut__.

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

Used to send a PUBACK control packet in response to a PUBLISH control packet using At Least Once Delivery QoS. If the packet id is 0, an __MQTTLib.ProtocolException__ will be raised.

### Setup(inSocketAdapter As MQTTLib.SocketAdapter, inConnectionSetup As MQTTLib.OptionsCONNECT)
  
### Subscribe(inOptions As MQTTLib.OptionsSUBSCRIBE)

### Unsubscribe(inOptions As MQTTLib.OptionsUNSUBSCRIBE)

