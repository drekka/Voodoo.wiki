_Please note that GraphQL support is a relatively new thing so if you would like to suggest changes or different ways it should work please start a [discussion topic](/drekka/Voodoo/discussions)._
 
Voodoo now supports matching GraphQL queries with responses. It works exactly the same as adding a RESTful API responses however there are some differences due to the nature of GraphQL. 

Firstly as GraphQL uses a single HTTP path rather than multiple like REST does, GraphQL endpoints do not use a _method_/_path_ signature to select a response. Instead they use a _**method**_/_**selector**_ signature where _method_ is either 'GET' or 'POST' as per the GraphQL standard, and the _selector_ is one of two options:

  
