Lecture 10

## SQL/PSM
SQL/**PSM** (*Persistent Stored Modules*) extends standard [[1_SQL Basics#SQL|SQL]] with [[1_SQL through API#SQL through API|general-purpose programming]] capabilities.

This allows developers to write procedural code in SQL directly.

### Procedure
A procedure has no return value.
```sql
CREATE PROCEDURE procedure_name(parameters)
local_variables
procedure_body;
```

### Function
A function has a return value.
```sql
CREATE FUNCTION function_name(parameters)
local_variables
function_body;
```

To call the function:
```sql
SET variable = CALL function_name(parameters)
```

### Augment vs API
Augmenting SQL allows for:
- **more processing features** for the DBMS
- **more application logic** pushed closer to the data itself, less code

However,
- SQL is already **too big**. SQL/DBMS is not for everything
- Complicated optimization, hard to guarantee safety

