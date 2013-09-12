The Phantom codebase is organized into multiple modules with the intent of allowing customization and extensibility as a goal. The [[Maven dependencies]] and [[Phantom architecture]] pages are recommended reads before assembling/implementing your own proxy.
The following examples are used to explain steps involved in writing your own proxy:

* [[Http proxy]] - explains proxy access to a deployed Http service
* [[Thrift proxy]] - explains proxy access to a deployed Thrift service
* [[Command Protocol]] - explains Phantom support for a custom TCP based protocol
* [[Other Protocol proxy]] - explains creating all the building blocks (code and configuration) for a proxy using a protocol/transport that is not yet supported out of the box by Phantom.