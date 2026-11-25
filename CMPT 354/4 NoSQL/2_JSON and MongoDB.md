Lecture 13

## JSON
*JavaScript Object Notation* (**JSON**) is more lightweight and easier to parse than [[1_XML and XPath#XML|XML]]. It conforms to JavaScript syntax, and is widely used in the web.

In JSON, **Arrays** and **Objects** are different *things*.

**Arrays** are enclosed by square brackets `[ ]`, and include a comma-separated list of things (other arrays, objects, numbers, strings, integers, etc). **Order matters.** These are arrays:
- `["Alpha", "Bravo", "Charlie"]`
- `[5,6,7,8,9]`
- `[ [1,2], [3], [4,5,6] ]`
- `[true, false]`
- `[ {"name":"Alpha"}, {"name":"Bravo"} ]`

**Objects** are enclosed by curly brackets `{ }`, and include a comma-separated list of **keys** (*attribute name*, string) and **values** (arrays, objects, numbers, strings, integers, etc). **Order does not matter**. These are objects:
- `{"title": "Book title", "author": "John Doe", "year": 2026}`
- `{"authors": ["Alpha", "Bravo", "Charlie"], "price": 20.55}`


---
## MongoDB
MongoDB uses JSON for the database to be easy to scale. It has good support for indexing, partitioning, and replication.

A MongoDB **database** consists of **collections**. Each collection consists of **documents**. A document is a JSON object with an `_id` attribute.

### Querying
MongoDB uses the **dot notation**. (analogous to [[1_XML and XPath#XPath|XPath]]'s `/`) Use a dot `.` to step n the path. Use a JSON object to query with conditions. For example:

Return all books
```js
db.bibliography.find()
```

Books with title "MongoDB"
```js
db.bibliography.find({title: "MongoDB"})
```

Books with title containing "Database" or "database" and price is lower than 50
```js
db.bibliography.find({title:/[dD]atabase/, price:{$lt:50}})
```

Books with price between 70 and 100
```js
db.bibliography.find({$and:[
	{price:{$gte:70}},
	{price:{$lte:100}}
]})
```

Books with a subsection called "My subsection"
```js
db.bibliography.find({"sections.section.title": "My subsection"})
```

Books with the first author "Alpha"
```js
db.bibliography.find({"authors.0": "Alpha"})
```

### Projecting
Pass a second argument into `find()` with a JSON object containing attributes to be projected. Use value `false` to omit it from the result, use `true` to return it.

`_id` is returned by default.

For example, returning prices of books that are lower than 50
```js
db.bibliography.find(
	{price:{$lt:50}},
	{_id: false, price: true}
)
```

### Sorting
Use the `.sort(sortBy)` method after `find()`. In `sortBy`, pass a JSON object containing attributes to be sorted by. Use value `1` for ascending and `-1` for descending.

For example, sorting the book prices in ascending order
```js
db.bibliography.find().sort({price: 1})
```

### Aggregation pipeline
For a more complex query, we can use aggregation to perform a sequence of "steps".
- Selection (`$match`), projection (`$project`), sorting (`$sort`)
- Computing/adding attributes (`$addFields`)
- Unnesting embedded arrays (`$unwind`)
- Restructuring output (`$replaceRoot`)
- Transform and filter arrays (`$map`/`$filter`)
- Join (`$lookup`)
- Group (`$group`), aggregate (`$sum`), collect into an array (`$push`)

Use the `.aggregate()` method on the document and pass in an array of steps.

In the examples below, assume this JSON document:
```json
[
	{
		"_id": "12345",
		"name": "Mark Carney",
		"birth_date": "1965-03-16",
		"gender": "man",
		"roles": ["Party Leader", "Prime Minister", "MP"],
		"affiliations": [
			{"name": "Liberal", "status": "current"},
			...
		]
	},...
]
```

**Example 1:** To select → project → sort:
```js
db.people.aggregate([
	{$match:{
		"affiliations.name": {$in: [
			"Conservative", "Conservative Party of Canada"
		]}
	}},
	{$project: {
		_id: false,
		name: true,
		gender: true
	}},
	{$sort: {
		name: 1
	}}
])
```

**Example 2:** Using `$unwind` to unnest an array:
```js
db.people.aggregate([
	{$match:{
		"name": "Mark Carney"
	}},
	{$unwind: "$roles"}
])
```

We get:
```json
[
	{
		"name": "Mark Carney",
		"roles": "Party Leader",
		...
	},
	{
		"name": "Mark Carney",
		"roles": "Prime Minister",
		...
	},
	{
		"name": "Mark Carney",
		"roles": "MP",
		...
	}
]
```

**Example 3:** Using `$map`, compacting from:
```
"affiliations": [
	{"name": "Affiliation 1", ...},
	{"name": "Affiliation 2", ...},
]
```

to:
```
"compact_affiliations": ["Affiliation 1", "Affiliation 2"]
```

```js
db.people.aggregate([
	{$addFields: {
		compact_affiliations: {
			$map: {
				input: "$affiliations",
				as: "affiliation",
				in: "$$affiliation.name"
			}
		}
	}},
	{$project: {
		_id: false,
		name: true,
		affiliations: "$compact_affiliations"
	}}
])
```

Here, in `$map`, we iterate through `input` using the `as` variable (in this case, basically `for affiliation in affiliations`). For each element, the `in` is evaluated.

Use `$$` for new variables created during execution, in this case the `affiliation` variable was newly created for the iteration.

**Example 4:** Using `$group`, counting people by gender and list their names
```js
db.people.aggregate([
	{$group: {
		_id: "$gender",
		count: {$sum: 1},
		list: {$push: "$name"}
	}}
])
```

