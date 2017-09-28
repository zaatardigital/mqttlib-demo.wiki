## What is MQTTLib?
MQTTLIb is a library developed to use the MQTT protocol in applications written in Xojo. I comes as a module containing the classes, interfaces and other stuff.

## What is MQTT?
From [Wikipedia](https://en.wikipedia.org/wiki/MQTT):
> MQTT (MQ Telemetry Transport or Message Queue Telemetry Transport) is an ISO standard (ISO/IEC PRF 20922) publish-subscribe-based "lightweight" messaging protocol for use on top of the TCP/IP protocol. It is designed for connections with remote locations where a "small code footprint" is required or the network bandwidth is limited. The publish-subscribe messaging pattern requires a message broker. The broker is responsible for distributing messages to interested clients based on the topic of a message. Andy Stanford-Clark and Arlen Nipper of Cirrus Link authored the first version of the protocol in 1999.

## For what kind of project?
As of the date of this writing, MQTTLib is still in development and has only be tested in desktop projects and in a single thread (main thread) environment. While it may work in other types of project, it needs more extensive testing on those platforms. I'd be pleased to have your feedback and suggestions if you are testing it on any environment.

## What kind of connection does it support?
 * For now, it handles the TCP connection only.
 * Although it hasn't been seriously tested yet, it should also work with the [SSLSocket](https://docs.xojo.com/index.php/SSLSocket) if you provide a correctly setup instance to the TCPSocketAdapter class's constructor. The SSLSocket inherits from the [TCPSocket](https://docs.xojo.com/index.php/TCPSocket) and TCPSocketAdapter only use methods and events from TCPSockets.
 * Web sockets support might be implemented in the future.

## Can I use it for free?
MQTTLib is published under the very permissive MIT license. Providing that you include the copyright and license notice in any copy of your source or compiled software, you can do whatever you want.