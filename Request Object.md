When using a dynamic response via a Swift closure or javascript function, the first argument passed is a reference to the incoming request. This object has a number of properties that can be queries when deciding how to respond.

# Standard properties

The request argument contains all the standard HTTP request properties you would expect:


| Property | iOS type | Javascript type | Description |
|---|---|---|---|
| `method` | `HTTPMethod` | `String` | The HTTP method. |
| `headers` | `[String:String]` | `Object` | The incoming request headers. <br />In iOS this is tagged with `@dynamicMemberLookup` so header values can be accessed using the key as a property name. <br />In Javascript this is an object with all the header values as properties. Note that if there are duplicate headers, their values will be grouped into an array. |
| `path` | `String?` | `String` | The path part of the incoming URL. ie. `/accounts/user`. |
| `query` | `String` | `String` | The untouched query string from the incoming URL. For example `?firstname=Derek&lastname=Clarkson`. |
| `body` | `Data?` | `String` | The raw body of the incoming request. |

# Voodoo properties

Apart from the usual `path`, `query` and other arguments, Voodoo also adds a range of convenience properties that perform commonly applied transforms for you:

| Property | iOS type | Javascript type | Description |
|---|---|---|---|
| `pathComponents` | `[String]` | `Array` | The `path` split up into it's components. ie. `/accounts/user` would be split into the array `["/",  "accounts", "user"]`. This is most useful when functionality is layered in RESTful style APIs and you want to make decisions based on various path components. Note that the first component (`/`) is the root indicator as opposed to the component separator used for the rest of a path. |
| `pathParameters` | `[String:String]` | `Object` | Any parameters extracted from the path. For example, if the endpoint path is `/accounts/:user` and an incoming request has the path `/accounts/1234` then this contains the key value `"user":"1234"`. <br />In iOS this is tagged with `@dynamicMemberLookup` the parameter values can be accessed using the key as a property names. <br />In Javascript this is an object with all the parameters values as properties. |
| `queryParameters` | `[String:String]?` | `Object` | The extracted query parameters. For example `?firstname=Derek&lastname=Clarkson` would result in the key value pairs `"firstname":"Derek"` and `"lastname":"Clarkson"`. Note that it is possible for query parameters to repeat with different values. For example `?search=books&search=airplanes`. If found, duplicates are mapped into a single array under the one key with all the value in the order specified. ie. `"search":["books","airplanes"]`. <br />In iOS this is tagged with `@dynamicMemberLookup` the parameter values can be accessed using the key as a property names. <br />In Javascript this is an object with all the parameters values as properties.|
| `bodyJSON` | `Any?` | `Object` | If the `Content-Type` header specifies a payload of JSON, this will attempt to deserialise the body and return the resulting object. That object will usually be either a single value, array or a dictionary/map. |
| `bodyYAML` | `Any?` | `Object` | If the `Content-Type` header specifies a payload of YAML, this will attempt to deserialise the body and return the resulting object. That object will usually be either a single value, array or a dictionary/map. |
| `formParameters` | `[String:String]` | `Object` | If the `Content-Type` header specifies that the body contains form data, this will attempt to deserialise it into a dictionary/map and return it. |
| `graphQLRequest` | `GraphQLRequest?` | `Object` | If the incoming request matches the [specification for a GraphQL request](https://graphql.org/learn/serving-over-http/#post-request) then this will deserialise that request and return it. |

