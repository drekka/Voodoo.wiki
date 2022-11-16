Each YAML configuration file can contain either a single endpoint, or a list of endpoints. Each endpoint is composed of two parts. The **selector** and the **response**:

```yaml
<selector>
<response>
```

The selector defines how this endpoint is matched to an incoming request. The response is how to respond to that request.

Voodoo currently supports two types of selectors. Selectors that identify HTTP RESTful requests, and selectors that identify GraphQL requests.

# HTTP selectors

HTTP RESTful selectors match on two key aspects of an incoming request. The HTTP method and the URL path. They are defined by the use of a top level `http` key with a nested `api` key that defines the HTTP method and path to match on.

```yaml
http:
  api: <method> <path>
```

# GraphQL selectors

GraphQL selectors don't need a path key because all GraphQL request are sent to the same path. So GraphQL requests are identified by the top level `graphQL` key and the nested `method` key. As GraphQL only accepts requests using the `GET` or `POST` methods, those the only values that can be specified for `method`. 

After the `method` key, the next part of the selector is either a `operations` or `query` key. `operations` for matching based on one or more operation names in the incoming query, and `query` if you want to match based on the query itself.

**Single operation**

```yaml
graphQL:
  method: <get or post>
  operations: <operation>
```

**Multiple operations**
```yaml
graphQL:
  method: <get or post>
  operations: 
    - <operation-name>
    - <operation-name>
    - ...
```

**Query**
```yaml
graphQL:
  method: <get or post>
  query: <GraphQL-query> 
```

`query` matches are the most complicated. Basically you specify a GraphQL which is matched against the incoming query and if it is a subset of it in terms of operations, fields and variables then it is considered a match. 

# Responses

An endpoint response can take one of 4 possible forms.

## Simple

A simple response is where the top level `response` key with a nested `status` key containing the HTTP status code to return. Depending on that, other keys such as `headers` and `body` may also be present to further define the response to return.

```yaml
response: <response>
  status: <http-status-code>
  <other-keys>
```

Depending on the HTTP status code there may be other keys you can add to further define the response. For example, what type of body and headers to return.

*For details, see [Endpoint responses](Endpoint-responses).*

## Inline dynamic javascript

This form of a dynamic endpoint has the javascript function in the YAML endpoint definition like this:

```yaml
http: 
  api:<method> <path>
javascript: |
  function response(request, cache) {
      // generate the response here
  }
```
  
It's the simplest form of a YAML based dynamic response. and for details of building a dynamic response, *see [Dynamic endpoints](Dynamic-endpoints).*

## File based dynamic javascript

This form of dynamic response only varies in that instead of having the javascript function in the YAML endpoint, it's stored in an external javascript file referenced by the endpoint like this:
  
```yaml
http:
  api: <method> <path>
javascriptFile: <js-file-name>
```
 
This is convenient when you have a number of endpoints listed in the YAML file, or you want to store the javascript in a file with a `js` extension so it can be easy edited.  
  
# YAML file references

As well as endpoints you can also make references to other YAML files. When Voodoo is loading a YAML config file, if it comes across a single string instead of a HTTP or GraphQL endpoint, it checks to see if that string is actually a path to another YAML file. If so, it then reads that file. 

```yaml
<reference-to-another-YAML-file>
```

For example:

```yaml
- login.yml
- accounts.yml
- accounts/customer-accounts.yml
```

This allows you to "compose" your endpoints using a mix of endpoint definitions and YAML file references which allow you to effectively re-use endpoints in multiple files. 