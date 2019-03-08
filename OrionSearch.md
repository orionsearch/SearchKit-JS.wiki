#### Description
```js
class OrionSearch {
	/* Data management */
	constructor(database, filters = []) {}
	add() {}

	/* Search */

	get OSSearchType() {
		quick,
		normal,
		advanced
	}

	perform(query, type=1, completion) {}

	/* Plugins */
	registerPlugin(plugin) {}
}
```

# Usage
`OrionSearch` is the main object of this framework. It will coordinate and operates all the operations and queries inside your database. This is how you construct it:
```js
const db = new OSDatabase()
/* ... */
const os = new OrionSearch(db, ["author", "type"])
```

> **Filters**
>
> Filters are a way of filtering the data. It's very similar to GitHub's search filters like `is:issue` or `language:javascript` that acts as conditions.

## Performing queries
Queries are an important part of the research experience. That's why querying the database is extremely simple:
```js
const db = new OSDatabase()
/* ... */
const os = new OrionSearch(db, ["author", "type"])

const query = new OSQuery("Rose are red type:poem") // "Rose are red" + filter looks for a poem

const type = os.OSSearchType.normal // Will perform normal search

os.perform(query, type, record => {
   // Will call this function for every records
})
```