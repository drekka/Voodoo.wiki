To define an endpoint's response for a matched incoming request you have a variety of options depending on whether y

# Core responses

There are two core responses.

<details>
<summary><h2>Raw</h2></summary>

Generates HTTP response with the supplied status code, headers and body. This is the base for most of the convenience responses which merely wraps it with a fixed status code.

**Swift**

> ```swift
> .raw(_: HTTPResponseStatus, headers: HeaderDictionary? = nil, body: Body = .empty)
> ```
> 
> Note: `HeaderDictionary` is an alias for `[String:String]`, `Body` refers to [the response body](Endpoint-response-bodies).


**YAML**

> In YAML a raw response is returned for any status code not recognised as being one of the convenience responses below.
> 
> ```yaml
> response:
>   status: <status-code>
>   headers: ~
>   body:
>     type: <body-type>
>     ...
> ```

**Javascript**

> ```javascript
> return Response.raw(code, body, headers)
> ```

</details>

<details>
<summary><h2>Dynamic</h2></summary>

**Swift**

Calls a `handler` closure which is expected to return the response to the incoming request.

```swift
.dynamic(_ handler: (HTTPRequest, Cache) async -> HTTPResponse)
```

**YAML**

```yaml
```

**Javascript**

Javascript provides dynamic responses in YAML. The signature of the javascript function looks like this:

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

