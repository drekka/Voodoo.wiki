For a lot of [endpoint responses](Endpoint-responses) you can specify a body to return.

In an XCTest these can be accessed through the `HTTPResponse.Body` enum like this:

```swift
return .ok(body: .json(["featureFlag": true]))
```

In Javascript, the same is done through the  `body` object like this:

```javascript
return Response.ok(Body.json({"featureFlag": true})); 
```

Here are the available body options:

| iOS | Javascript | Description |
|---|---|---|
| <code>.empty</code> | `.empty()` | Generates an empty zero length body. This is the default used when you don't specify a body. |
| `.template(_ templateName: String, templateData: TemplateData? = nil, contentType: String = Header.ContentType.applicationJSON)` | `.template(name, contentType, templateData)` | Searches the server's [mustache template directory](Configuration) for a matching file and returns it's content as the body of the response. This body defaults to a `Content-Type` of `application/json` but you can use the `contentType` argument if you want that set to something else.<br />`templateData` is any additional data you want injected into the content before it is returned. See the [mustache templating engine](Mustache-templating-engine) for details. |
| `.json(_ payload: Any, templateData: TemplateData? = nil)` | `.template(name, contentType, templateData)` | Encodes the passed payload object as JSON before passing it to the mustache engine for data injection. The object can be any valid JSON encodable type.<br />This body adds a `Content-Type` header of `application/json` to the response.<br />`templateData` is any additional data you want injected into the content before it is returned. See the [mustache templating engine](Mustache-templating-engine) for details. |
| `.yaml(_ payload: Any, templateData: TemplateData? = nil)` | `.template(name, contentType, templateData)` | Encodes the passed payload object as YAML before passing it to the mustache engine for data injection. The object can be any valid YAML encodable type.<br />This body also adds a `Content-Type` header of `application/yaml` to the response.<br />`templateData` is any additional data you want injected into the content before it is returned. See the [mustache templating engine](Mustache-templating-engine) for details. |
| `.text(_ text: String, templateData: TemplateData? = nil)` | `.text(text, templateData)` | Treats the passed payload as text. <br />This also automatically adds a `Content-Type` header of `text/plain` to the response.<br />`templateData` is any additional data you want injected into the text before it is returned. See the [mustache templating engine](Mustache-templating-engine) for details. |
| `.file(_ url: URL, contentType: String)` | `.file(url, contentType)` | Reads the contents of the passed file and returns it with the specified content type. <br />_Note: This content is not passed to the mustache engine._ |
| `.data(_ data: Data, contentType: String)` | N/A | Returns the passed `Data` with the specified content type.<br />This option is only available on the Swift APIs. IT also encodes the data in a suitable format.<br />_Note: This content is not passed to the mustache engine._  |

Note: `TemplateData` an alias for `[String:Any]`.