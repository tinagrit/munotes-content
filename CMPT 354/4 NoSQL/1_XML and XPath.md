Lecture 12

## Semi-structured Data
[[1_Database and DBMS#Relational Databases|Relational databases]] are **highly structured**. All data resides in tables, and the schema of these tables must be clearly defined before entering any data. *Texts* are **highly unstructured**. It is free form, and readers need to infer the structures.

**Semi-structured data** has some structure. It ensures that data is well-formatted, and if needed, well-structured. For example, books are structured into chapters, sections, paragraphs, etc.


---
## XML
The *eXtensible Markup Language* (**XML**) is a text-based markup language that lets data **self-describes** its structure. XML is **portable** (no heavy API needed), **flexible** (represent anything, structured or not), and **extensible** (schema changed easily).

In XML, **order may be important**, unlike in relational databases.

XML puts contents between the **opening tag** `<title>` and the **closing tag** `</title>`. The tag and the content make up an **element**.

```xml
<title>My title</title>
```

These elements can be nested.

```xml
<book>
	<title>Book title</title>
	<author>John Doe</author>
	<year>2026</year>
</book>
```

Attributes can be added to the tag itself. The `id` attribute must start with a non-number and must be unique.

```xml
<book price="100.00">
	...
```

An XML document is **well-formed** if it:
- contains a single root element (wrap everything in one root)
- properly nests elements
- uses XML lexical conventions (use `&gt;` for `>`, `&lt;` for `<`, and `&amp;` for `&`)

An XML document typically starts with a processing instruction, such as:

```xml
<?xml version="1.0"?>
```

Use `<!-- -->` to comment, for example:

```xml
<!-- This is a comment -->
```


> [!tip] XML Schema
> While XML does not require a set schema, it can be set using a *Document Type Definition* (**DTD**) or a **.xsd** *XML Schema*. These can help guard against errors and facilitate information exchange.

### XPath
XPath is a **query language** for XML. It specifies path expressions that match XML data by navigating the tree.

For example, in this XML tree:

```xml
<bibliography>
	<book>
		<title>Book 1</title>
		<author>Author 1</author>
	</book>
	<book>
		<title>Book 2</title>
		<author>Author 2</author>
	</book>
	<book>
		<title>Book 3</title>
		<author>Author 3</author>
	</book>
</bibliography>
```

By making this XPath query:

```
/bibliography/book/author
```

It will return every author elements reachable via that path.

XPath constructs include:
- `/`: separator between steps in the path
- `name` match tag name
- `*` match any child
- `@name` match attribute name
- `@*` match any attribute
- `//` match any descendent element or current element
- `.` match current element
- `..` match parent element

Use square brackets `[condition]` to add conditions to the query. For example:

All books priced lower than 50
```
/bibliography/book[@price<50]
```

Prices of all books with author "Author 1" and title "Book 1"
```
/bibliography/book[author='Author 1' and title='Book 1']/@price
```

Books priced between 20 and 50
```
/bibliography/book[price[. >=20 and . <= 50]]
```

Operators and functions that can be used in XPath include:
- `x+y`, `x-y`, `x*y`, `x div y`, `x mod y`
- `contains(x,y)` does string x contain substring y?
- `count(set)` counts the number of nodes in the set
- `position()` returns the position of the current node in the set
- `last()` returns the size of the set
- `name()` returns the tag name of the current element
- `id(identifier)` returns the element with identifier

For example:

All elements whose tag names contain "section" (e.g., "subsection")
```
//*[contains(name(), 'section')]
```

Title of the first section in each book
```
/bibliography/book/section[position()=1]/title
```


### XQuery
XQuery expressions can be [[#XPath]], quantified, aggregation, sorting, and more. While XPath returns a sequence of nodes, XQuery returns **a new result XML**.

To use XPath:
```
<result>
{
	doc("bib.xml")/bibliography/book[@price<50]
}
</result>
```

Things outside `{}` are copied to the output, and things inside `{}` are evaluated.

XQuery can include **FLWR** (*for*, *let*, *where*, *return*) expressions:
```
<result>
{
	for $b in doc("bib.xml")/bibliography/book
	let $p := $b/publisher
	where $b/year < 2000
	return
		<book>
			{ $b/title }
			{ $p }
		</book>
}
</result>
```


> [!tip] Unordered
> While ordering is important in XML, we can put `unordered` in front of `{}` in XQuery to override this constraint.

