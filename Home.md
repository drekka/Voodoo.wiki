![Voodoo](assets/title.png)


This wiki contains all the details of setting up and using the Voodoo server.

# What is Voodoo

Voodoo is a mock server designed for testing and developing applications. Essentially it's job is to simulates the responses a real server would make. This makes it particularly good for regression style testing. 

It's not designed for complicated processing, databases or other intensive tasks. 

To achieve this you configure it with a set of "Endpoints". An endpoint essentially being a 'signature' and a response. When Voodoo receives a request from an app that matches the signature, it then returns the pre-defined response. 

This makes Voodoo very fast. both to start and to response.

# Operating modes

Essentially Voodoo has two operating modes. Either as an embedded server within an Xcode XCTest, or as a command line server for use in other environments or whilst running and debugging apps. 

There are other jobs it can perform as well, being embedded within an app to act as an internal server for such purposes as a "demo" mode for example. 

In other words Voodoo is quite flexible as to how you can use it.

# Configuration

Voodoo was built with two main scenarios in mind. iOS XCode and Android testing. Both of these have quite different requirements. iOS via an API and Android via a command line. So to support both, Voodoo has are two ways to configure it. 

## Swift API

The first is via the Swift API for Xcode testing. First:

```swift
import Voodoo
```

Then start and configure the server via an enum driven API. For example:

```swift
func someTest() {
    let server = VoodooServer {
        Endpoint(.GET, "/config", response: .json(["featureFlag": true]))
        Endpoint(.POST, "/login", response: .ok())
        // .. etc.
    }
    
    app = XCUIApplication()
    app.launchArguments = ["--server", server.url.absoluteString]
    app.launch()
    
    // ... now test
}
```

## YAML & Javascript

The second way to configure Voodoo is to use YAML and Javascript. YAML to provide the configuration, Javascript for dynamic responses. This technique is quite flexible in how it can be setup and can be loaded from a directory of YAML documents, an initial YAML document that includes other YAML documents or any combination there of. For example:

`scenario1.yml` is an example of a single file with multiple endpoints. There are other ways to set this up :-)

```yaml
- http
    api get /config
    response:
      status: 200
      body:
        type: json
        data:
          featureFlag: true
- http
    api post /login
    response:
      status: 200              
```

Now that we have a configuration we can launch the server using Voodoo's command line launcher - `magic`:

```bash
$ magic --config scenario1.yml
```
