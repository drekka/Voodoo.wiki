_Please note that GraphQL support is a relatively new thing so if you would like to suggest changes or different ways it should work please start a [discussion topic](/drekka/Voodoo/discussions)._
 
Voodoo now supports matching [GraphQL](https://graphql.org) queries with responses. It works exactly the same as adding a RESTful API responses however there are some differences due to the nature of GraphQL. 

Firstly as GraphQL uses a single HTTP path rather than multiple like REST does, GraphQL endpoints do not use a _method_/_path_ signature to select a response. Instead they use a _**method**_/_**selector**_ signature where _method_ is either '**GET**' or '**POST**' as per the [GraphQL standard for HTTP queries](https://graphql.org/learn/serving-over-http), and the _selector_ is one of two options:

# Operation selectors

**Operation** selectors work by examining the operation names in incoming query and matching them against a list of supplied operation names. If *all* the supplied operation names exist in the incoming query then it's a match. For example:

<table>
<tr>
<th>Incoming query</th>
<th>Operations selector</th>
<th>Match</th>
</tr>
<tr>
<td rowspan="6"><pre>
query empireHeros {
  hero(episode: EMPIRE) {
    name
  }
}
query jediHeros {
  hero(episode: JEDI) {
    name
  }
}
</pre></td>
<td><pre>.operations("starTrekHero")</pre></td>
<td>No</td>
</tr>
<tr>
<td><pre>.operations("jediHero")</pre></td>
<td>Yes</td>
</tr>
<tr>
<td><pre>.operations("jediHero", "empireHero")</pre></td>
<td>Yes</td>
</tr>
<tr>
<td><pre>.operations("jediHero", "empireHero", "starTrekHero")</pre></td>
<td>No</td>
</tr>
</table>

# Query selectors

The other way to match an incoming GraphQL query is to write a GraphQL query that matches it. Basically it's like using a query on a query. If the query is a subset of the incoming query in terms of names and fields, then it is considered to be a match and the corresponding response will be returned. For example:

<table>
<tr>
<th>Incoming query</th>
<th>Query selector</th>
<th>Match</th>
</tr>
<tr>
<td rowspan="6"><pre>
query empireHeros {
  hero(episode: EMPIRE) {
    name
    rank
  }
}
query jediHeros {
  hero(episode: JEDI) {
    name
    rank
  }
}
</pre></td>
<td>
<pre>
.query("""
    query jediHeros {
      hero(episode: JEDI) {
        name
      }
    }
    """)
</pre></td>
<td>Yes</td>
</tr>
<tr>
<td>
<pre>
.query("query { hero { name }}")
</pre></td>
<td>Yes</td>
</tr>
<tr>
<td>
<pre>
.query("query jediHeros { hero { name rank }}")
</pre></td>
<td>Yes</td>
</tr>
<tr>
<td>
<pre>
.query("query jediHeros { hero { name age }}")
</pre></td>
<td>No</td>
</tr>
<tr>
<td>
<pre>
.query("query { villain { name }}")
</pre></td>
<td>No</td>
</tr>
</table>

# Responses

GraphQL has the same range of responses that RESTful HTTP requests have using the same values. Generally this mostly be JSON responses as that is how GraphQL works, however if you want, any other type of response can be generated. See [Swift responses]() and [Javascript responses]() for details of the options available. 
