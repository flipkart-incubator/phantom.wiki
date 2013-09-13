Phantom proxies also support protocol and transport specific additional configurations.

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