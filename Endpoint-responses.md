To define an endpoint's response for a matched incoming request you have a number of pre-built options loosely defined as two groups. There are two core options for generating a response, then there are a variety of convenience responses built on top of them.

# Core responses

<details>
<summary><h2>Raw</h2></summary>

This is the base in which all the other responses are built. It generates HTTP response with the supplied status code, headers and body. The convenience responses merely wrap this passing a fixed status code.

**Swift**

> ```swift
> HTTPResponse.raw(_: HTTPResponseStatus, headers: HeaderDictionary? = nil, body: Body = .empty)
> ```
> 
> Note: `HeaderDictionary` is an alias for `[String:String]`, `Body` refers to [the response body](Endpoint-response-bodies).

**YAML**

> ```yaml
> response:
>   status: <status-code>
>   headers: ~
>   body:
>     type: <body-type>
>     # More values depending on the type.
> ```
> 
> `headers` and `body` are optional.

**Javascript**

> ```javascript
> return Response.raw(code, body, headers)
> ```

</details>

<details>
<summary><h2>Dynamic</h2></summary>

**Swift**

> Dynamic responses in Swift are defined using a `handler` closure which is expected to return the actual response to the incoming request.
> 
> ```swift
> HTTPResponse.dynamic(_ handler: (HTTPRequest, Cache) async -> HTTPResponse)
> ```

**YAML**

To define a dynamic response in YAML
```yaml
```

**Javascript**

Javascript provides dynamic responses in a YAML config. The signature of the javascript function looks like this:

```javascript
function response(request, cache) {
   return Response./* response-type */()
}
``` 


  <br />** | 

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

