Once you have matched an incoming request, you need to define an endpoint's response to that request. There are a variety of responses you can make. Two core responses, then a variety of convenience responses built on top of them.

# Core responses

<details>
<summary><h2>Raw</h2></summary>

A "raw" response is a fixed response where you specify all the values that can be returned. HTTP status, headers, whether there is a body and the data for it. The convenience responses are built on top of the raw response, passed pre-defined status codes and data.

**XCTest & Swift**

> Signature
> ```swift
> HTTPResponse.raw(_: HTTPResponseStatus, headers: HeaderDictionary? = nil, body: Body = .empty)
> ```
> Where `HeaderDictionary` is an alias for `[String:String]`, and `Body` is [the response body enum](Endpoint-response-bodies).
> 
> Examples
> 
> ```swift
> HTTPEndpoint(.GET, "/path", .raw(.ok))
> HTTPEndpoint(.GET, "/path", .raw(.badRequest, headers: ["Error": "missing data"]))
> HTTPEndpoint(.GET, "/path", .raw(.ok, headers: ["Error": "missing data"]))
> GraphQLEndpoint(.GET, .operations("getConfig"), .raw(.ok, body: .json(["featureFlag": true]))
> HTTPEndpoint(.GET, "/path", .dynamic { _,_ in 
>    .raw(.ok, body: .json(["featureFlag": true]))
> })
> ```


**YAML**

> Signature
>
> ```yaml
> response:
>   status: <status-code>
>   headers: ~
>   body:
>     type: <body-type>
>     # More values depending on the type.
> ```
> 
> Where `headers` and `body` are optional.
> 
> Examples
>
> ```yaml
> - http:
>     api: get /path
>   response:
>     status: 200
> - http:
>     api: get /path
>   response:
>     status: 404
>     headers:
>       error: Unable to find resource
> - graphQL:
>     method: get
>     operations: getConfig
>   response:
>     status: 200
>     body:
>       type: json
>       data:
>         featureFlag: true
> ```

**Javascript**

> ```javascript
> return Response.raw(code, body, headers)
> ```

</details>

<details>
<summary><h2>Dynamic</h2></summary>

[Dynamic responses](Dynamic-endpoints) allows an endpoint to dynamically decide on a response by executing a Swift closure or javascript function. _See [Dynamic endpoints](Dynamic-endpoints) for further details on setting these up._

</details>

# Convenience responses

Convenience responses are really just wrappers around the `raw(...)` core response with a predefined HTTP Status code.

| iOS | Javascript | HTTP Status code |
|---|---|---|
| 201 | `.created(headers: HeaderDictionary? = nil, body: Body = .empty)` | `.created(body, headers)` | 201 |
| `.accepted(headers: HeaderDictionary? = nil, body: Body = .empty)` | `.accepted(body, headers)` | 202 |
| `.movedPermanently(_ url: String)` | `.movedPermanently(url)` | 301 |
| `.temporaryRedirect(_ url: String)` | `.temporaryRedirect(url)` | 307 |
| `.permanentRedirect(_ url: String)` | `.permanentRedirect(url)` | 308 |
| `.badRequest(headers: HeaderDictionary? = nil, body: Body = .empty)` | `.badRequest(body, headers)` | 400 |
| `.unauthorised(headers: HeaderDictionary? = nil, body: Body = .empty)` | `.unauthorised(body, headers)` | 401 |
| `.forbidden(headers: HeaderDictionary? = nil, body: Body = .empty)` | `.forbidden(body, headers)` | 403 |
| `.notFound` | `.notFound()` | 404 |
| `.notAcceptable` | `.notAcceptable()` | 406 |
| `.tooManyRequests` | `.tooManyRequests()` | 429 |
| `.internalServerError(headers: HeaderDictionary? = nil, body: Body = .empty)` | `.internalServerError(body, headers)` | 500 |

