Each YAML configuration file can contain either a single endpoint, or a list of endpoints. 

## Endpoint definitions

An endpoint definition can take one of 4 possible forms.

### Simple

```yaml
http:
  api: <method> <path>
response: <response>
```

The `signature` tells Voodoo how to match incoming requests. `response` tells it how to respond and provides the HTTP status, optional headers, and body. For example
  
```yaml
http: 
  api: get /config
response:
status: 200
headers: { config-version: 1.0 }
body:
  type: json
  data: {
    some-flag: true
  }
``` 
  
### Inline javascript

```yaml
http: 
  api:<method> <path>
javascript: |
  function response(request, cache) {
      // generate the response here
  }
```
  
This is the simplest form of a YAML configured dynamic response. For example

```yaml  
http:
  api: get /config
javascript: |
  function response(request, cache) {
      if request.headers.app-version == 1.0 {
          return Response.ok(
              Body.json({
                  some-flag: true  
              }),
              { config-version: 1.0 }
          );
      } else {
          return Response.ok(
              Body.json({
                  some-flag: false  
              }),
              { config-version: 1.1 }
          );
      }
  }
```

### Javascript file reference
  
```yaml
http:
  api: <method> <path>
javascriptFile: <js-file-name>
```
 
Also defining a dynamic response endpoint, this form references an external javascript file instead of have the code inline. This is convenient when you have a number of endpoints listed in the YAML file, or you want to store the javascript in a file with a `js` extension so it can be easy edited.  

```yaml
http:
  api: get /config
javascriptFile: get-config.js
```
  
## YAML file reference

```yaml
<reference-to-another-YAML-file>
```

Instead of a data structure with a `signature` value defining the endpoint, this references another YAML file, effectively including it. This is most useful for situations where you want to define endpoints and then include them in other configurations which define various scenarios you want to load.

```yaml
- login.yml
- accounts.yml
- accounts/customer-accounts.yml
```
