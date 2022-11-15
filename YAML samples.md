Here is a simple file that returns a fixed response.

```yaml
http:
  api: get /config
response:
  status: 200
  body:
    type: json
    data: {
      version: 1.0
    }
```

## YAML endpoint file with various inclusions

This file contains a number of responses and inclusions. It's a good example of defining multiple responses in a single file.

```yaml
# Simple endpoint
- http:    api: post /created/text
  response:
    status: 201
    headers: ~
    body:
      type: text
      text: Hello world!
      templateData: ~

# Included YAML file
- TestConfig1/get-config.yml

# Inline javascript dynamic response
- http:    api: get /javascript/inline
  javascript: |
    function response(request, cache) {
        if request.parthParameter.accountId == "1234" {
            return Response.ok();
        } else {
            return Response.notFound();
        }
    }
    
# Referenced javascript file
- http:    api: get /javascript/file
  javascriptFile: TestConfig1/login.js 
```

## Javascript response file

Javascript response file.

```javascript
function response(request, cache) {
    return Response.ok(Body.text("hello world!"));
}
```
