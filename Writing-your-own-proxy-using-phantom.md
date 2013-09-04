The Phantom codebase is organized into multiple modules with the intent of allowing customization and extensibility as a goal. The [[Maven dependencies]] and [[Phantom architecture]] pages are recommended reads before assembling/implementing your own proxy.
The following examples are used to explain steps involved in writing your own proxy:

* Http Proxy - explains proxy access to a deployed Http service
* Thrift Proxy - explains proxy access to a deployed Thrift service
* Other protocol proxy - explains creating all the building blocks (code and configuration) for a proxy using a protocol/transport that is not yet supported out of the box by Phantom.