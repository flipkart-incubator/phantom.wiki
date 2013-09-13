Phantom is a high performance proxy for accessing distributed services. It is an RPC system with support for different transports and protocols. Phantom finds many uses:
* Proxy for protocols like Http and Thrift - for e.g. protecting a website/app from latent upstream services
* Build Composite services that delegate to a number of upstream services - for e.g. a Mobile API platform
* Deploy highly localized business logic - for e.g. rule based ordering of results from a service call 

Motivation for creating Phantom and design overview 
is described in this [Proxies for resilience and fault tolerance in SOA](http://tech-blog.flipkart.net/2013/07/proxies-for-resilience-and-fault-tolerance-in-distributed-soa) blog post.

Content delivery web-sites like [Flipkart](http://www.flipkart.com) may be classified as highly-available and latency-sensitive service clients. Web sites are often implemented using diverse technology stacks that may include (and not limited to) non-threaded applications like PHP, Ruby, Python, etc. There are valid reasons for using a language like PHP for building web-sites:
* It is good for front-end development and templating
* Provides good agility, especially when starting out to create the website and going through quick iterations of build-deploy-validate-build.

However, the process-per-request model of these technologies result in applications incurring a high cost for making parallel calls, IO intensive operations, aggregation of calls, etc. The cost is amplified at scale - at tens of millions of calls per day, and result in large deployment footprints of web-servers.

The following illustrations from a presentation on [Lessons from scaling the Flipkart website](http://www.slideshare.net/slashn/slash-n-tech-talk-track-2-website-architecturemistakes-learnings-siddhartha-reddy) demonstrate the benefits of using a proxy:

<table>
<tr><td colspan="2">Writing application logs to a file</td></tr>
<tr>
<td>Directly from PHP</td>
<td>Using a proxy(fk-w3-agent i.e Phantom)</td>
</tr>
<tr>
<td><img src="https://github.com/Flipkart/phantom/raw/master/docs/Logging-php.png"</img></td>
<td><img src="https://github.com/Flipkart/phantom/raw/master/docs/Logging-agent.png"</img></td>
</tr>
<tr><td colspan="2">Composing service responses using a proxy</td></tr>
<td colspan="2" align="center"><img src="https://github.com/Flipkart/phantom/raw/master/docs/Composing-service-responses.png"</img></td>
<tr><td colspan="2">Loading application config from a DB</td></tr>
<tr>
<td>Directly from PHP - multiple DB calls(one connection per call)</td>
<td>Using a proxy(fk-w3-agent i.e Phantom)</td>
</tr>
<tr>
<td><img src="https://github.com/Flipkart/phantom/raw/master/docs/Config-php.png"</img></td>
<td><img src="https://github.com/Flipkart/phantom/raw/master/docs/Config-agent.png"</img></td>
</tr>
<tr><td colspan="2"></td></tr>
</table>

<iframe src="//player.vimeo.com/video/71766587?autoplay=1&amp;api=1" width="400" height="300" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>