The Thrift proxy leverages the Phantom extensibility support as described in [[Phantom architecture]].
It requires the following capabilities for it to behave as a totally transparent proxy for clients:
* TCP socket listener - that can receive Thrift requests. This is available as  [TCPNettyServer](https://github.com/Flipkart/phantom/blob/master/runtime/src/main/java/com/flipkart/phantom/runtime/impl/server/netty/TCPNettyServer.java) in the [runtime](https://github.com/Flipkart/phantom/tree/master/runtime) module.
* Thrift Codecs & Request processing - processes Thrift commands and relays it to the target server. This is available in the [channel-handler-thrift](https://github.com/Flipkart/phantom/tree/master/channel-handler-thrift) module
* Resilience and fault tolerance integration - to support timeouts, synchronous and asynchronous invocation and fallbacks. This is available in the [task-thrift](https://github.com/Flipkart/phantom/tree/master/task-thrift) module.
