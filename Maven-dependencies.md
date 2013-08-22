This page lists Maven Dependencies for applications that intend to use Phantom proxies and/or its Libraries.

## Phantom release repository
Phantom builds are distributed via the [Clojars](https://clojars.org/) community maintained repository for open source libraries. A sample Maven settings file with relevant public repositories is available here : [Maven user settings ](https://github.com/Flipkart/phantom/blob/master/docs/settings.xml) (**Note:** The artifactory settings may need to be suitably modified if you have a local instance or removed altogether if your build relies entirely on public repositories.)

Add the following repository to your Maven settings or POM build file to access releases builds:

```xml
<repository>
    <id>clojars</id>
    <name>Clojars repository</name>
    <url>https://clojars.org/repo</url>
</repository>
```