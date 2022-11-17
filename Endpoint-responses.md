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

See the [Raw](#raw) response for more details and examples.

<details>
<summary><h2>200 - ok</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.ok(headers: HeaderDictionary? = nil, body: Body = .empty)
> ```

**YAML**

> ```yaml
> response:
>   status: 200
>   headers: ~
>   body: ~
> ```

**Javascript**

> ```javascript
> Response.ok(body, headers)
> ```

</details>

<details>
<summary><h2>201 - created</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.created(headers: HeaderDictionary? = nil, body: Body = .empty)
> ```

**YAML**

> ```yaml
> response:
>   status: 201
>   headers: ~
>   body: ~
> ```

**Javascript**

> ```javascript
> Response.created(body, headers)
> ```

</details>

<details>
<summary><h2>202 - accepted</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.accepted(headers: HeaderDictionary? = nil, body: Body = .empty)
> ```

**YAML**

> ```yaml
> response:
>   status: 202
>   headers: ~
>   body: ~
> ```

**Javascript**

> ```javascript
> Response.accepted(body, headers)
> ```

</details>

<details>
<summary><h2>301 - Moved permanently</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.movedPermanently(_ url: String)
> ```

**YAML**

> ```yaml
> response:
>   status: 301
>   url: <new-url>
> ```

**Javascript**

> ```javascript
> Response.movedPermanently(url)
> ```

</details>

<details>
<summary><h2>307 - Temporary redirect</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.temporaryRedirect(_ url: String)
> ```

**YAML**

> ```yaml
> response:
>   status: 307
>   url: <new-url>
> ```

**Javascript**

> ```javascript
> Response.temporaryRedirect(url)
> ```

</details>

<details>
<summary><h2>308 - Permanent redirect</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.permanentRedirect(_ url: String)
> ```

**YAML**

> ```yaml
> response:
>   status: 308
>   url: <new-url>
> ```

**Javascript**

> ```javascript
> Response.permanentRedirect(url)
> ```
 
</details>

<details>
<summary><h2>400 - Bad request</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.badRequest(headers: HeaderDictionary? = nil, body: Body = .empty)
> ```

**YAML**

> ```yaml
> response:
>   status: 400
>   headers: ~
>   body: ~
> ```

**Javascript**

> ```javascript
> Response.badRequest(body, headers)
> ```

</details>

<details>
<summary><h2>401 - Unauthorized</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.unauthorized(headers: HeaderDictionary? = nil, body: Body = .empty)
> ```

**YAML**

> ```yaml
> response:
>   status: 401
>   headers: ~
>   body: ~
> ```

**Javascript**

> ```javascript
> Response.unauthorized(body, headers)
> ```

</details>

<details>
<summary><h2>403 - Forbidden</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.forbidden(headers: HeaderDictionary? = nil, body: Body = .empty)
> ```

**YAML**

> ```yaml
> response:
>   status: 403
>   headers: ~
>   body: ~
> ```

**Javascript**

> ```javascript
> Response.forbidden(body, headers)
> ```

</details>

<details>
<summary><h2>404 - Not found</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.notFound()
> ```

**YAML**

> ```yaml
> response:
>   status: 404
> ```

**Javascript**

> ```javascript
> Response.notFound()
> ```

</details>

<details>
<summary><h2>406 - Not acceptable</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.notAcceptable()
> ```

**YAML**

> ```yaml
> response:
>   status: 406
> ```

**Javascript**

> ```javascript
> Response.notAcceptable()
> ```

</details>

<details>
<summary><h2>429 - Too many requests</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.tooManyRequests()
> ```

**YAML**

> ```yaml
> response:
>   status: 429
> ```

**Javascript**

> ```javascript
> Response.tooManyRequests()
> ```

</details>

<details>
<summary><h2>500 - Internal server error</h2></summary>

**XCTest & Swift**

> ```swift
> HTTPResponse.internalServerError(headers: HeaderDictionary? = nil, body: Body = .empty)
> ```

**YAML**

> ```yaml
> response:
>   status: 500
>   headers: ~
>   body: ~
> ```

**Javascript**

> ```javascript
> Response.internalServerError(body, headers)
> ```

