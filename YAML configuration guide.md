# Xcode integration guide

The initial need for something like Voodoo was to support Swift UI testing through a local server instead of an unreliable development or QA server. This drove a lot of Voodoo's design.

## How does it work?

1. In the `setUp()` of your UI test suite you start and configure an instance of Voodoo.

2. Using a launch argument, pass Voodoo's URL to your app. 

3. Finally in `teardown()` clear the Voodoo instance otherwise Voodoo and the port will stay allocated until the end of the test run. 

   *Note that I said "test run". XCTest creates a new instance of the `XCTestCase` for each test within it, and it also keeps them in memory until the entire test run finishes. This means that if you do not dealloc Voodoo in `teardown()` it will stay there consuming it's port until the end of the test run, resulting in you running out of ports very fast.*

## Endpoints

To help with building endpoints in Swift there is an `Endpoint` type that can be created like this:

```swift
let endpoint = Endpoint(.GET, "/accounts/1234", .ok(body: .template("account-details-1234")
```