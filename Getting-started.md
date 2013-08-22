This page is a quick introduction to get you started writing your first proxy on Phantom.

Motivation for creating Phantom and design overview is described in this [Proxies for resilience and fault tolerance in SOA](http://tech-blog.flipkart.net/2013/07/proxies-for-resilience-and-fault-tolerance-in-distributed-soa) blog post.

# Phantom Examples
The examples that follow explore the various uses of Phantom.

## Example: Http proxy in 5 minutes
This is the simplest example and requires no coding effort. Please refer to [[Maven Dependencies]] to setup the requisite repository location in your Maven build settings.
The sample Http proxy simply forwards Http requests from clients (say browser) to a target server and relays the response received. You may configure different timeout parameters (more on this in later examples).

Follow these steps to setup and run your first Phantom proxy:

1. git clone Phantom 
1. Run `mvn clean install` in `sample-http-proxy` directory. This might take a while to download Phantom, Trooper and their dependencies from the various Maven repositories. 
1. Start the proxy in `sample-http-proxy` directory:

```xml
java -cp "./target/lib/*" \
org.trpr.platform.runtime.impl.bootstrap.BootstrapLauncher \
./src/main/resources/external/bootstrap.xml
```

1. A successful start will display a message like below on the console:

```xml
*************************************************************************
 Trooper __
      __/  \         Runtime Nature : SERVER
   __/  \__/         Component Container : com.flipkart.phantom.runtime.impl.spring.ServiceProxyComponentContainer
  /  \__/  \         Startup Time : 2,320 ms
  \__/  \__/         Host Name:ReguMac.local
     \__/
*************************************************************************
19:17:34.367 [main] INFO  o.t.p.r.i.bootstrap.spring.Bootstrap - ** Trooper Bootstrap complete **
```