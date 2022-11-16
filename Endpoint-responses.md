To define an endpoint's response for a matched incoming request you have a variety of options.

# XCTest

In an XCTest a response is part of an [HTTP](HTTP-Endpoints) or [GraphQL](GraphQL-Endpoints) endpoint as defined by the `HTTPResponse` enum.

```swift
Endpoint(.GET, "/config", response: .json(["featureFlag": true]))
```

# YAML

In a YAML file the response is defined like this:

```yaml
http:
  api: get /app/config
response:
  status: 200
  body:
    type: json
    data:
      featureFlag: true
```

# Javascript

In Javascript, the same is done through the  `Response` object like this:

```javascript
return Response.json({featureFlag: true}); 
```

# Core responses

These responses provide the core options you have when it comes to responding to a request.
#### Raw L3

#### Raw L4

A HTTP response with the supplied status code, headers and body. This is the base for most of the convenience responses which hard code the status code.

##### iOS
> `.raw(_: HTTPResponseStatus, headers: HeaderDictionary? = nil, body: Body = .empty)`

##### YAML

In YAML a raw response is returned for any status code not recognised as being one of the convenience responses below.
> ```
> response:
>   status: <status-code>
>   headers: ~
>   body:
>     type: <body-type>
>     ...
> ```

##### Javascript
> `.raw(code, body, headers)`

| iOS | YAML | Javascript | Description |
|---|---|---|---|
| `.raw(_: HTTPResponseStatus, headers: HeaderDictionary? = nil, body: Body = .empty)` | `.raw(code, body, headers)` | Returns a HTTP response with the supplied status code, headers and body. This is the base for most of the convenience responses which hard code the status code. |
| `.dynamic(_ handler: (HTTPRequest, Cache) async -> HTTPResponse)` | N/A | iOS only. Calls the `handler` closure which is expected to return the response to the incoming request. <br />*Javascript does not have a dynamic response option as it's dynamic ability is handled in the YAML configuration where you define either a fixed response or a javascript function.* | 

Note: `HeaderDictionary` is an alias for `[String:String]`, `Body` refers to [the response body](Endpoint-response-bodies).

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

