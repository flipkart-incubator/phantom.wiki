This page describes the motivation for creating Phantom. It details architecture principles, system design and technologies used in building Phantom. Key APIs for extensibility are also discussed here.

## Motivation for Phantom
The primary motivation for building Phantom is to improve availability of applications(say a web-site) that accesses a number of upstream services in a distributed SOA. Phantom aims to shield applications from latent services and support alternative execution when failures occur. Developers continue to build applications and services as they do today with Phantom providing most of the infrastructure required. This [blog post](http://tech-blog.flipkart.net/2013/07/proxies-for-resilience-and-fault-tolerance-in-distributed-soa/) is a detailed discussion on the topic.

## Design Principles
The Phantom closely resembles a [Reverse Proxy](http://en.wikipedia.org/wiki/Reverse_proxy) in functionality. Additionally, it also provides an API and execution environment for highly localized business logic that is significant enough for it to qualify as an independent service. Design principles for Phantom RPC system:

* Prevent cascading failures – Fail fast and Recover quickly 
* Provide Reasonable fallbacks around failures – the exact behavior can be service specific 
* Support for multiple protocols and codecs in order to enable transparent proxying – Unix Domain Sockets, TCP/IP and Http, Thrift 
* High performance runtime with low overhead – ability for a single local instance to handle hundreds of millions of API/Service calls per day 

## System Design
The following infographic highlights layers, key technologies and component groups in the Phantom system design:

![Phantom system design](https://github.com/Flipkart/phantom/raw/master/docs/Phantom%20architecture.png)

The layer abstraction in the design helps to: 
* Support incoming requests using a number of protocols and transports. New ones (say UDP) may be added as needed. Mixing different incoming(e.g Http) and outgoing (e.g. Thrift) transports are also supported. 
* Create protocol specific codecs – e.g. Http, Thrift. Adding a new Thrift proxy end-point requires only configuration edits, no code change needed. 
* Automatic wrapping of API calls with Hystrix commands with reasonable defaults for Thread/Semaphore isolation and Thread pools. Users of Phantom are not required to program to the Hystrix API and focus on implementing service calls and fallback behavior. Fallback behavior is influenced by configured parameters(timeouts, thread pool size) and real time statistics comprising latent requests, thread-pool rejections and failure counts (see Hystrix’s support for this : [How Hystrix works](https://github.com/Netflix/Hystrix/wiki/How-it-Works)) 
* Define an API layer for calling services. This is optional and promotes request-response data driven interfaces. 

## Phantom technology stack
Phantom is inspired by [Twitter Finagle](https://github.com/twitter/finagle) and leverages capabilities from the following technologies:
* [Netty](http://netty.io/) - Used to implement socket listeners that handle incoming proxy requests
* [Unix Domain Sockets](https://en.wikipedia.org/wiki/Unix_domain_socket) - Highly efficient socket library suited for high volume IPC
* [Netflix Hystrix](https://github.com/Netflix/Hystrix) - Resilience and Fault tolerance framework that supports multiple levels of call isolation, fallback and monitoring.
* [Trooper](https://github.com/regunathb/Trooper) - Library of extensions and utilities over [Spring](https://github.com/SpringSource/spring-framework) that provides Bootstrapping, classpath & configpath scanning, Component API Lifecycle Management.

## Phantom modules
The [[Maven dependencies]] page lists the various modules of Phantom along-with a brief description of the contained implementation. You may re-visit the page to understand how the design layers and component grouping described in this page map to implementation modules.

## Extensibility
Phantom and the technology stack it leverages has reasonable API and configurability which enable developers to create new proxy implementations. The extension mechanisms include:
* Socket Listeners - These are implemented either as regular Java I/O socket listeners (or) Netty Bootstrap, and supporting classes. Phantom abstracts some of this behavior in API and implementations like : [NetworkServer](https://github.com/Flipkart/phantom/blob/master/runtime/src/main/java/com/flipkart/phantom/runtime/spi/server/NetworkServer.java) , [UDSOIOServer](https://github.com/Flipkart/phantom/blob/master/runtime-oio-uds/src/main/java/com/flipkart/phantom/runtime/impl/server/oio/UDSOIOServer.java), [UDSNettyServer](https://github.com/Flipkart/phantom/blob/master/runtime-netty-uds/src/main/java/com/flipkart/phantom/runtime/impl/server/netty/UDSNettyServer.java) , [TCPNettyServer](https://github.com/Flipkart/phantom/blob/master/runtime/src/main/java/com/flipkart/phantom/runtime/impl/server/netty/TCPNettyServer.java)
* Netty Channel Handlers - Transport and Protocol specific Netty ChannelBuffer, ChannelHandler and Decoder implementations. See : [ThriftNettyChannelBuffer](https://github.com/Flipkart/phantom/blob/master/channel-handler-thrift/src/main/java/com/flipkart/phantom/runtime/impl/server/netty/channel/thrift/ThriftNettyChannelBuffer.java) , [HttpChannelHandler](https://github.com/Flipkart/phantom/blob/master/channel-handler-http/src/main/java/com/flipkart/phantom/runtime/impl/server/netty/handler/http/HttpChannelHandler.java) , [ThriftChannelHandler](https://github.com/Flipkart/phantom/blob/master/channel-handler-thrift/src/main/java/com/flipkart/phantom/runtime/impl/server/netty/handler/thrift/ThriftChannelHandler.java), [ThriftBufferDecoder](https://github.com/Flipkart/phantom/blob/master/channel-handler-thrift/src/main/java/com/flipkart/phantom/runtime/impl/server/netty/decoder/thrift/ThriftBufferDecoder.java)
* Proxy Handler API - Provides ability to process data received from the Socket listeners and after protocol/transport specific codecs have been applied via the Netty Channel Handlers. See : [AbstractHandler](https://github.com/Flipkart/phantom/blob/master/task/src/main/java/com/flipkart/phantom/task/spi/AbstractHandler.java) , [TaskHandler](https://github.com/Flipkart/phantom/blob/master/task/src/main/java/com/flipkart/phantom/task/impl/TaskHandler.java) , [HystrixTaskHandler](https://github.com/Flipkart/phantom/blob/master/task/src/main/java/com/flipkart/phantom/task/impl/HystrixTaskHandler.java) , [HttpProxy](https://github.com/Flipkart/phantom/blob/master/task-http/src/main/java/com/flipkart/phantom/http/impl/HttpProxy.java) , [ThriftProxy](https://github.com/Flipkart/phantom/blob/master/task-thrift/src/main/java/com/flipkart/phantom/thrift/impl/ThriftProxy.java)
* Declarative, Dependency-Injection driven deployments of proxies - Convention-over-configuration approach of defining Socket Listeners, Channel handler pipelines and Proxy handlers as beans in files by name : `spring-proxy-listener-config.xml` and `spring-proxy-handler-config.xml`. See : [Listener configuration file](https://github.com/Flipkart/phantom/blob/master/sample-http-proxy/src/main/resources/external/spring-proxy-listener-config.xml) , [Handler configuration file](https://github.com/Flipkart/phantom/blob/master/sample-http-proxy/src/main/resources/external/spring-proxy-handler-config.xml)