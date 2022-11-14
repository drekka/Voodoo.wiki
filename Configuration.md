Voodoo has variety of configuration options. Some specific to the server and some related to endpoints. For the command line it's done through arguments to `magic`.

# XCTest configuration

Configuration for the Swift XCTest API is handled through arguments on the `VoodooServer` class. The initialiser looks like this:

```swift
public init(portRange: ClosedRange<Int> = 8080 ... 8090,
                graphQLPath: String = "/graphql",
                useAnyAddr: Bool = false,
                templatePath: URL? = nil,
                templateExtension: String = "json",
                filePaths: [URL]? = nil,
                verbose: Bool = false,
                hummingbirdVerbose: Bool = false,
                @EndpointBuilder endpoints: () -> [Endpoint] = { [] }) throws {
    // ..
}
```

# Configuration options

| `VoodooServer` initialiser argument | Magic argument | Default | Description |
|---|---|---|---|
| N/A | `-c`<br />`--config` | | `magic` only, required.<br />The path to the directory or initial YAML file that defines the server configuration. If a directory path is passed then the directory (and sub-directories) will be scanned. All YAML files found will be read for endpoints to configure. If a single YAML file is passed then it is assumed that the file, and any files it links to, contain the entire configuration. <br />`magic` will not start without this argument being passed. |
| `portRange` | `-p`<br />`--port-range` | 8080...8090 | Defines the port range that Voodoo will search to find a free port to start on. If no free port is found then an error will be thrown. |
| `graphQLPath` | N/A | `/graphql` | The path that GraphQL requests are expected to arrive on. |
| `useAnyAddr` | `--use-any-addr` | `false` | If set to true changes the servers IP address from the home address (`127.0.0.1`) to the "all" address (`0.0.0.0`). This is mostly for when running the server inside a container such as a docker container where the internal IP is not available to outside clients. |
| `templatePath` | `-t`<br />`--template-path` | | The path to a folder that contains mustache templates to use for generating responses. The templates are expected to have the extension specified by the template extension argument.<br /> The paths of the files in the folder will be used as the template keys. <br />If a `nil` is passed to the Swift argument or the `magic` argument is not passed then no path will be set and no templates will be available. |
| `filePaths` | `-f` ...<br />`--file-path` ... | | In Swift you pass an array. On the command line you can pass multiple of these arguments.<br />Specifies one or more directory paths where files can be served from. If a request comes into the server which is not handled by a registered endpoint, then the path component of the request is checked against these directories. If it matches a file, then that file is returned as the response to the incoming request.<br />This is typically used to serve things like web content.
| `verbose` | `--verbose` | `false` | If `true` puts Voodoo into verbose mode which means it logs the endpoints it finds, incoming requests and other related data. | 
| `hummingbirdVerbose` | `--hummingbird-verbose` | `false` | If enabled, tells the internal hummingbird server to verbose log information. |
| `endpoints` | N/A | | Swift API only. <br />A list of endpoints to configure the server with. Note that endpoints can also be added after the server is started. Also note that this is configured as a [Swift Result Builder](https://docs.swift.org/swift-book/LanguageGuide/AdvancedOperators.html#ID630) which means less boilerplate is needed to build the list of endpoints. |

