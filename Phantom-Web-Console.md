Phantom Web Console is available for monitoring and configuration purposes. It has two components: A dashboard and a configuration console. The default URL for the console is: http://localhost:8081/admin/dashboard
###  Dashboard
The dashboard is basically the Hystrix dashboard, and enables real time monitoring of your proxies. The dashboard shows the metrics of each command (defined in the TaskHandler) that is executed. It includes the QPS, various counters (success request count, thread pool request count, timed out request count, ... ), metrics on response time. It also shows whether the circuit is open or close.

![Monitor](https://github.com/Flipkart/phantom/raw/master/docs/Service%20Proxy.png)

A single command explained:

![Command](https://github.com/Netflix/Hystrix/wiki/images/dashboard-annoted-circuit-640.png)

For more information, have a look at: https://github.com/Netflix/Hystrix/wiki/Dashboard

###  Configuration
