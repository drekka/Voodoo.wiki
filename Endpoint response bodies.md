For a lot of [endpoint responses](Endpoint-responses) you can specify a body to return.

In an XCTest these can be accessed through the `HTTPResponse.Body` enum like this:

```swift
return .ok(body: .json(["featureFlag": true]))
```

In Javascript, the same is done through the  `body` object like this:

```javascript
return Response.ok(Body.json({"featureFlag": true})); 
```

# Responses

*Note in the responses below, `TemplateData` an alias for `[String:Any]`.*

<details>
<summary><h2>Empty</h2></summary>

Generates an empty zero length body in the response.

*Note: As empty is the default you don't need to specify it.*

**XCTest & Swift**
> ```swift
> HTTPResponse.Body.empty
> ```

**YAML**

> ```yaml
> response:
>   status: 200
>   body:
>     type: empty
> ```

**Javascript**

> ```javascript
> Body.empty()
> ```

</details>

<details>
<summary><h2>Template</h2></summary>

Searches the server's [mustache template directory](Configuration) for a matching file and returns it's content as the body of the response. This body defaults to a `Content-Type` of `application/json` but you can use the `contentType` argument if you want that set to something else.

* `templateName` - The name of the template to render.

* `templateData` - Any additional data you want injected into the content before it is returned. 

* `ContentType` - (Optional) The HTTP content type to return in the `Content-Type` header of the response. Defaults to `application/json` if not specified.
 
*See the [mustache templating engine](Mustache-templating-engine) for details of how a template is rendered.*

**XCTest & Swift**
> ```swift
> HTTPResponse.Body.template(_ templateName: String, templateData: TemplateData? = nil, contentType: String = Header.ContentType.applicationJSON)
> ```

**YAML**

> ```yaml
> response:
>   status: 200
>   body:
>     type: template
>     name: <template-name>
>     contentType: <(optional) http-content-type>
> ```

**Javascript**

> ```javascript
> Body.template(name, contentType, templateData)
> ```

</details>

<details>
<summary><h2>JSON</h2></summary>

Encodes the passed payload object as JSON before passing it to the mustache engine for data injection. The object can be any valid JSON encodable type.

This body adds a `Content-Type` header of `application/json` to the response.

* `payload/data` - The data you wish to serialise to JSON. If this data contains any mustache tags they will be injected after the conversion. 

* `templateData` - Any additional data you want injected into the content before it is returned. 
 
*See the [mustache templating engine](Mustache-templating-engine) for details of how a template is rendered.*

**XCTest & Swift**
> ```swift
> HTTPResponse.Body.json(_ payload: Any, templateData: TemplateData? = nil)
> ```

**YAML**

> ```yaml
> response:
>   status: 200
>   body:
>     type: json
>     data: <data-to-encode>
>     templateData: ~
> ```

**Javascript**

> ```javascript
> Body.json(data, templateData)
> ```

</details>

<details>
<summary><h2>YAML</h2></summary>

Encodes the passed payload object as YAML before passing it to the mustache engine for data injection. The object can be any valid JSON encodable type.

This body adds a `Content-Type` header of `application/yaml` to the response.

* `payload/data` - The data you wish to serialise to YAML. If this data contains any mustache tags they will be injected after the conversion. 

* `templateData` - Any additional data you want injected into the content before it is returned. 
 
*See the [mustache templating engine](Mustache-templating-engine) for details of how a template is rendered.*

**XCTest & Swift**
> ```swift
> HTTPResponse.Body.yaml(_ payload: Any, templateData: TemplateData? = nil)
> ```

**YAML**

> ```yaml
> response:
>   status: 200
>   body:
>     type: yaml
>     data: <data-to-encode>
>     templateData: ~
> ```

**Javascript**

> ```javascript
> Body.yaml(data, templateData)
> ```

</details>

<details>
<summary><h2>Text</h2></summary>

Treats the passed payload as text.

This body adds a `Content-Type` header of `text/plain` to the response.

* `text` - The text to return as the body of the response. If this data contains any mustache tags they will be injected after the conversion. 

* `templateData` - Any additional data you want injected into the content before it is returned. 
 
*See the [mustache templating engine](Mustache-templating-engine) for details of how a template is rendered.*

**XCTest & Swift**
> ```swift
> HTTPResponse.Body.text(_ text: String, templateData: TemplateData? = nil)
> ```

**YAML**

> ```yaml
> response:
>   status: 200
>   body:
>     type: text
>     text: <text-to-return>
>     templateData: ~
> ```

**Javascript**

> ```javascript
> Body.text(text, templateData)
> ```

</details>

<details>
<summary><h2>File</h2></summary>

Reads the contents of the passed file and returns it with the specified content type.

_Note: This content is not passed to the mustache engine._

* `file` - A reference to the file whose contents will be returned as the body of the response. 

* `ContentType` - (Optional) The HTTP content type to return in the `Content-Type` header of the response.
 
**XCTest & Swift**
> ```swift
> HTTPResponse.Body.file(_ url: URL, contentType: String)
> ```

**YAML**

> ```yaml
> response:
>   status: 200
>   body:
>     type: file
>     file: <file-path>
>     contentType: <content-type-of-file>
> ```

**Javascript**

> ```javascript
> Body.file(url, contentType)
> ```

</details>

<details>
<summary><h2>Data</h2></summary>

Returns the passed `Data` with the specified content type.

_Note: This content is not passed to the mustache engine._

* `data` - The raw data to return as the body of the response. 

* `ContentType` - (Optional) The HTTP content type to return in the `Content-Type` header of the response. 
 
**XCTest & Swift**
> ```swift
> HTTPResponse.Body.data(_ data: Data, contentType: String)
> ```

**YAML**

N/A

**Javascript**

N/A

</details>
