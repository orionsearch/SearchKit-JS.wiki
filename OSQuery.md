#### Definition
```js
class OSQuery {
    // methods
    constructor(s, lang = "en", keys = null) {}
    // Getters
    get keys() {}
    get str() {}
    get parsed() {}
}
```

# Usage
`OSQuery` is an object that represents a search query. It makes the process of parsing and tokenizing a query without the need for user's interaction. It currently supports 57 languages (ISO 639-1):

<table><tr><td>af</td><td>ar</td><td>hy</td><td>eu</td><td>bn</td><td>br</td><td>bg</td><td>ca</td><td>zh</td><td>hr</td><td>cs</td><td>da</td><td>nl</td><td>en</td><td>eo</td><td>et</td><td>fi</td><td>fr</td><td>gl</td><td>de</td><td>el</td><td>ha</td><td>he</td><td>hi</td><td>hu</td><td>id</td><td>ga</td><td>it</td><td>ja</td><td>ko</td><td>ku</td><td>la</td><td>lt</td><td>lv</td><td>ms</td><td>mr</td><td>no</td><td>fa</td><td>pl</td><td>pt</td><td>ro</td><td>ru</td><td>sk</td><td>sl</td><td>so</td><td>st</td><td>es</td><td>sw</td><td>sv</td><td>th</td><td>tl</td><td>tr</td><td>uk</td><td>ur</td><td>vi</td><td>yo</td><td>zu</td></tr></table>

The query object can also specify which column to search in using the `keys` array. This will mostly be useful in the Quick searches, but it works on all `OrionSearch.OSSearchType`.

#### Construction
```js
const query = new OSQuery("Articles about Donald Trump")
```