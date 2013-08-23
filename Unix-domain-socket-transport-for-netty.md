The "netty-uds" Maven module under Phantom is a UDS transport implementation for Netty and is compliant with Netty version 3.3.x. This transport is a port of the Netty OIO transport implementation and uses UDS specific API. It may be used independently of Phantom and has dependencies only on [Netty](http://netty.io/) and [junixsocket](https://code.google.com/p/junixsocket/) libraries. 

## Key features of this transport are:
* Act as a drop-in UDS transport for Netty similar to the existing TCP over OIO implementation. Has API compatibility with Netty 3.3.x.
* Has been tested in production deployment at scale and has no known issues.
* Suitable for running Netty based servers/proxies on the same host as the application client using it - for e.g. on a PHP web server that might need to access a number of remote upstream services. Avoids TCP overhead and issues around frequent opening and closing of TCP sockets. Scales to 1000+ client connections per second on a single deployment.  

## Maven artifact
This Maven artifacts follows the same versioning number as Phantom releases and is available in the same distribution repository - see [[Maven dependencies]]

| GroupID/Org | ArtifactID/Name | Version |
|:------------|:----------------|:------------|
| com.flipkart.phantom    | netty-uds   |  $Phantom_release_version           
