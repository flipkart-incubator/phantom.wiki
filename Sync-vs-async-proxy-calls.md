Phantom proxies support synchronous and asynchronous(fire-and-forget) invocations. Sync calls are used mostly in user-facing functions while async invocation may be suited for logging and metrics collection where execution guarantees are not needed (or) where the end user is unaffected by delayed execution.

Default invocation mode is synchronous, unless specified otherwise. The following options are available for asynchronous execution:

### Async execution of all calls received on a socket
This configuration is effective at the layer where protocol specific request processing is handled i.e. at Netty Channel handlers. A sample configuration for enabling this is as follows(note the use of `AsyncCommandProcessingChannelHandler`):
```xml
<bean id="asyncCommandChannelPipelineFactory" class="com.flipkart.phantom.runtime.impl.server.netty.ChannelHandlerPipelineFactory">
    <property name="channelHandlerBeanNamesMap">
        <map>
            <entry key="commandBufferDecoder" value="commandBufferDecoder"/>
            <entry key="commandHandler" value="asyncCommandProcessingChannelHandler"/>
        </map>
    </property>
</bean>
<bean id="commandBufferDecoder" class="com.flipkart.phantom.runtime.impl.server.netty.decoder.command.CommandBufferDecoder" scope="prototype"/>
<bean id="asyncCommandProcessingChannelHandler" class="com.flipkart.phantom.runtime.impl.server.netty.handler.command.AsyncCommandProcessingChannelHandler" scope="prototype">
    <property name="defaultChannelGroup" ref="defaultChannelGroup"/>
    <property name="repository" ref="taskHandlerRepository"/>
</bean>
```
### Async execution of all calls to a specific Handler 
Handler specific enabling of async processing may be required if a socket is required to process both sync and async invocations. This can be enabled on a per handler basis by setting a property like:
`com.flipkart.phantom.task.spi.AbstractHandler.setCallInvocationType(AbstractHandler.ASYNC_CALL)`. This is a one time setting for a handler and is usually done at initialization (say within class constructor) or specified via dependency-injection in the Spring beans as follows:
```xml
<bean class="com.flipkart.phantom.sample.handler.ArithmeticTaskHandler">
   <property name="callInvocationType" value="1"/>
</bean>
```