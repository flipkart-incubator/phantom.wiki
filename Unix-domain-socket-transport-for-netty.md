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

## Building the transport
Note that the [junixsocket](https://code.google.com/p/junixsocket/) library is distributed via the downloads page of the project site [junixsocket downloads](https://code.google.com/p/junixsocket/downloads/list). The Java binaries will need to be added to your local Maven repository (or) a local Artifactory (if one exists) using these identifiers:

```xml
<groupId>org.newsclub</groupId>
<artifactId>junixsocket</artifactId>
<version>1.3</version>
```

Build is required only if code is modified, else use stable releases from distribution repository.
* git clone Phantom
* cd to netty-uds
* run "mvn clean install"

## Using the transport
A Netty Bootstrap may be created using this transport as follows:
```xml
OioServerSocketChannelFactory serverSocketChannelFactory = new OioServerSocketChannelFactory(this.getServerExecutors(), this.getWorkerExecutors());
serverSocketChannelFactory.setSocketFile(this.socketFile);
Bootstrap bootstrap = new ServerBootstrap(serverSocketChannelFactory);
```
A complete implementation of a Netty server instance that follows the Phantom server API is available here:
[Phantom UDS Netty Server](https://github.com/Flipkart/phantom/blob/master/runtime-netty-uds/src/main/java/com/flipkart/phantom/runtime/impl/server/netty/UDSNettyServer.java)

A sample Spring based configuration snippet of a Phantom UDS Netty Server and its channel handler pipeline factory:

```xml
<!-- UDS Netty Server -->
<bean id="udsServer" class= "com.flipkart.phantom.runtime.impl.server.netty.UDSNettyServer">
	<property name="socketName" value="${proxy.core.server.uds.socketName}" />
	<property name="socketDir" value="${proxy.core.server.uds.socketDir}" />
	<property name="defaultChannelGroup" ref="defaultChannelGroup"/>
	<property name="pipelineFactory" ref="commandChannelPipelineFactoryUDS"/>
 </bean>		 
<!--  ChannelHandlerPipelineFactory for Command protocol -->
<bean id="commandChannelPipelineFactoryUDS" class="com.flipkart.phantom.runtime.impl.server.netty.ChannelHandlerPipelineFactory">
	<property name="channelHandlerBeanNamesMap">
		<map>
			<entry key="commandBufferDecoder" value="commandBufferDecoder"/>				
			<entry key="commandHandler" value="commandProcessingChannelHandler"/>
		</map>
	</property>
</bean>		
8< .... ignoring config for beans like commandBufferDecoder and commandProcessingChannelHandler .... >8
```