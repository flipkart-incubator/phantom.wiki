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