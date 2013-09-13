Phantom proxies support protocol and transport specific additional configurations.

### Task handler configurations
The following optional Task handler configurations may be used:

```xml
<bean class="com.xxx.phantom.handlers.AgentCacheTaskHandler">
    <!-- Initialization commands (optional) -->
    <property name="initializationCommands">
        <map>
            <entry key="commandName" value="AgentCacheConfig" />
            <entry key="Max" value="12000" />
	</map>
    </property>
    <!-- Additional Hystrix Properties (optional) -->
    <property name="executorTimeouts">
        <map>
            <entry key="commandName" value="timeOut" />
        </map>
    </property>
    <property name="threadPoolSizeParams">
        <map>
            <entry key="poolName" value="threadPoolSize" />
        </map>
    </property>
    <property name="commandPoolSizeParams">
        <map>
            <entry key="commandName" value="threadPoolSize" />
        </map>
    </property>
</bean>
```

### Thrift proxy configurations
The following optional Thrift proxy configurations may be used:

```xml
<bean id="CmsThriftProxy" class="com.flipkart.phantom.thrift.impl.proxy.DefaultThriftProxy">
    <property name="thriftServiceClass" value="thrift.ArithmeticService"/>
    <!-- Additional Hystrix Properties (optional) -->
    <property name="executorTimeouts">
        <map>
            <entry key="commandName" value="timeOut" />
        </map>
    </property>  
    <property name="proxyExecutorTimeout" value="500"/>
    <property name="proxyThreadPoolSize" value="50"/>  
</bean>
```