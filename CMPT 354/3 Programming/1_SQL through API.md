Lecture 10

## SQL through API
**API** (*Application Programming Interface*) offers a way to use [[1_SQL Basics#SQL|SQL]] with **general purpose** programming languages, such as C or Python.

At **runtime**, the application sends SQL commands to the [[1_Database and DBMS#DBMS|DBMS]], then the results are converted to **objects**.

### Impedance Mismatch
An issue where:
- SQL operates on a **set of records** at a time, but
- Low-level languages (such as C) operate on **one record** at a time

This is managed by using an **iterator** (cursor). 
- ***Opening*** the result table positions the cursor before the first row
- The program can repeatedly call ***get next*** to move the cursor over and return that row. An error is thrown is no more rows are there
- ***Closing*** the table cleans it up and releases the resources

This iterator approach is found in most database APIs, with slightly different syntaxes. Some support more methods.

### Python SQLAlchemy
By ***creating a connection***, we allocate resources for the connection, and sets up the communication between the program and the DBMS.

```python
from sqlalchemy import create_engine, text
engine = create_engine(...)

with engine.begin() as conn:
	result = conn.execute(text('SELECT * FROM Users'))
```

Here, the **connection** (`conn`) is created through the SQLAlchemy **engine**. The query, represented as a **string**, is sent through the connection.

`result` is an iterable object. We can iterate over it to return one row of results at a time.

```python
for name, address in result:
	print(name + ' lives at ' + address)
```

We can also use try-catch to catch any exception, such as a [[7_Constraints#Constraints|constraint]] violation.

```python
try:
	result = ...
except Exception as e:
	print(e)
```

To use a python variable inside the SQL statement, use `:variable` in the query and pass in a dictionary `dict(variable=variable)` in the execute method.

```python
uid = int(input('Enter the user ID: '))
age = int(input('Enter the new age: '))

while True:
	result = conn.execute(text("""
		UPDATE Users SET age = :age
		WHERE uid = :uid
	"""),dict(age=age, uid=uid))
```

### Prepared Statements
When we send an SQL string to the DMBS (like the age-update example above), it will *parse, analyze, optimize, compile, then execute*, **every time**. 

If our application uses the same query but with different parameters multiple times, **prepared statements** can help **optimize**.

```python
conn.execute(text("""
	PREPARE update_age AS
	UPDATE Users SET age = $1
	WHERE uid = $2
"""))
```

Here, the age parameter is set to `$1` and the uid parameter is set to `$2` (PostgreSQL parameter placeholder).

Then later, possibly in a loop, we can call the prepared statement:

```python
conn.execute(text("""
	EXECUTE update_age(:age, :uid)
"""),dict(age=age, uid=uid))
```

The DBMS would *parse, analyze, optimize, and compile* **only once** during the preparation, and *execute* **each time** it is called.

### SQL Injection
While the SQL query is represented as a string, to pass in a Python variable, we have to use the `:variable` and `dict(variable=variable)` procedure. This is to **prevent SQL injection** attack.

If we concatenate the text, for example:

```python
conn.execute(text("SELECT * FROM Users WHERE name = '" + name + "'"))
```

If that `name` variable was maliciously inputted as `Robert'; DROP TABLE Users;--`, SQL will interpret our query as:

```sql
SELECT * FROM Users WHERE name = 'Robert';
DROP TABLE Users;
--'
```

The *Users* table will be deleted after selecting the user. (`--` is notation for single line comment)

If we had used the parameter properly:
```python
conn.execute(text("SELECT * FROM Users WHERE name = :name"), dict(name=name))
```

The database API would have properly **sanitized** the input and added **escape characters** to ensure user inputs aren't interpreted as SQL queries.

