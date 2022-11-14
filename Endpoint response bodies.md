For a lot of [endpoint responses](Endpoint-responses) you can specify a body to return.

In an XCTest these can be accessed through the `HTTPResponse.Body` enum like this:

```swift
return .ok(body: .json(["featureFlag": true]))
```

In Javascript, the same is done through the  `body` object like this:

```javascript
return Response.ok(Body.json({"featureFlag": true})); 
```

These are the available body options you can choose from:

| iOS | Javascript | Description |
|---|---|---|
| `.empty` | `.empty()` | Generates an empty zero length body. This is the default used when you don't specify a body. |
| `.template(_ templateName: String, templateData: TemplateData? = nil, contentType: String = Header.ContentType.applicationJSON)` | `.template(name, contentType, templateData)` | Searches the server's [mustache template directory](Configuration) for a matching file and returns it's content as the body of the response. This required the `contentType` to be passed as the content type of the data in the file cannot necessarily be deduced.<br />`templateData` is any additional data you want injected into the content before it is returned. See the [mustache templating engine](Mustache-templating-engine) for details. |
| `.json(_ payload: Any, templateData: TemplateData? = nil)` |  | Encodes the passed payload object as JSON before passing it to the mustache engine for data injection. The object can be any valid JSON encodable type.<br />This automatically adds the correct `Content-Type` header to the response.<br />`templateData` is any additional data you want injected into the content before it is returned. See the [mustache templating engine](Mustache-templating-engine) for details. |

Note: `TemplateData` an alias for `[String:Any]`.