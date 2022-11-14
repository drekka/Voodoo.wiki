## When do I need a mock server?

Whether you need a mock server or not very much comes down to the app you are testing, the networking code you have written and your individual testing philosophies. 

When your app contains networking code that's easy to inject into or you are not too worried about testing the networking layer, it's often simpler to just inject mocks that can take over and pretend to be the server. This avoids networking completely. 

But sometimes the code's old, written by someone who hasn't given testing much consideration, or you simply want to be sure that every single layer in your app is tested. Then a mock server becomes a good idea.

## How do I ensure my mock server is the same as my production server?

You can't. 

Any mock server (or injected mock) is only going to be as good as the setup you give it and that will only change when you change it. So using a mock server will mean an on-going tech debt in terms of maintaining the setup and data it uses.

## There's a bazillion mock servers out there, why do we need another?

Simply because I've never found one that had all the featured I was looking for. Namely, fast, usable for both iOS and Android, parallel friendly, templatible responses, path arguments, dynamic responses, etc, etc.

None of the offerings I found matched my criteria, most missing more than a few. So having built a number of custom mock servers for clients over the years, I decided to build a more generic one that could be used for any number of projects.

Hence Voodoo, which is designed to take all the features I could never find and make them as easy to use as possible.

## What dependencies does Voodoo have?

To build this project I used a number of 3rd party projects. However you don't need to worry about these as the build will download them as needed. but FYI, here is a list of what Voodoo is built around and the features they provide:

* [Hummingbird][hummingbird] - A very fast and well written Swift NIO based server - This is the core that Voodoo is built around.

* [Yams][yams] - An API to read YAML configuration files.

* [JXKit][jxkit] - A facade to Swift's JavascriptCore and it's Linux equivalent so that Voodoo can run on both platforms. 

* [Nimble][nimble] - Simply the best assertion framework for unit testing. Not a direct dependency, just used to test Voodoo.

* [Swift Argument Parser][swift-argument-parser] - The API that the command line program is built on.  

* [AnyCodable][any-codable] - Allows `Any` to be `Codable`. Used extensively to handle response payloads. 

* [GraphQL][graphql] - Provides all the [GraphQL](https://graphql.org) parsing so that queries can be matched. 
  
[hummingbird]: https://github.com/hummingbird-project/hummingbird
[yams]: https://github.com/jpsim/Yams
[jxkit]: https://github.com/jectivex/JXKit
[nimble]: https://github.com/Quick/Nimble
[swift-argument-parser]: https://github.com/apple/swift-argument-parser
[any-codable]: https://github.com/Flight-School/AnyCodable
[graphql]: https://github.com/GraphQLSwift/GraphQL
