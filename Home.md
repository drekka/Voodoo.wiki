![Voodoo](assets/title.png)


This wiki contains all the details of setting up and using the Voodoo server.

# Operating modes

Essentially Voodoo has two operating modes. Either as an embedded server within an Xcode XCTest, or as a command line server for use in other environments or whilst running and debugging apps. It can also be embedded within an app to act as an internal server for such purposes as a "demo" mode for example. In other words it's quite flexible as to how you can use it.

# Configuration

Because there are two main scenarios for using Voodoo which are quite different (Xcode testing and command line) there are two ways to configure it. 

## Swift API

The first is via the Swift API made available by importing:

```swift
import Voodoo
```

From there you can start and configure the server via an enum driven API. For example:

```swift
let server = VoodooServer {
    Endpoint(.GET, "/path", response: .ok())
}

```


## YAML & Javascript

The second way to configure Voodoo is to use YAML and Javascript. YAML to provide the configuration, Javascript for dynamic responses. This technique is quite flexible in how it can be setup and can be loaded from a directory of YAML documents, an initial YAML document that includes other YAML documents or any combination there of. 