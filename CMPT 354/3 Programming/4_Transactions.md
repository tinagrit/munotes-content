Lecture 11

## Transactions
A [[1_Database and DBMS#DBMS|DBMS]] is **multi-user**. It must have a logic to handle actions that are acted simultaneously.

A **transaction** is a sequence of operations with **ACID** properties:
- **Atomic**: operations cannot be left half done, it must either be done or not done
- **Consistency**: if all database [[7_Constraints#Constraints|constraints]] are satisfied at the start, they should remain satisfied after the transaction
- **Isolation**: transactions are executed in complete isolation from each other
- **Durability**: if the DBMS crashes after `COMMIT`, all effects of the transaction must remain in the database after it comes back

When the user executes an [[1_SQL Basics#SQL|SQL]] statement, a transaction is **started**. If many statements are executed at once, it is considered one transaction.
- `COMMIT` command commits the transaction, **effects are made final**. Many DBMS support `AUTOCOMMIT`, PostgreSQL has it on by default.
- `ROLLBACK` aborts the transaction.

> [!tip] Schema operations implicitly commit
> [[7_Constraints#Modifying schema|Schema operation]] commands like `CREATE TABLE` is often difficult to undo, and will implicitly commit after executing.

### Atomicity
DBMS achieves atomicity by **logging** statements to support undo.

Partial effects of a transaction must be undone when:
- the user uses `ROLLBACK`
- the DBMS crashes before committing
- a constraint is violated

### Consistency
The consistency of the database is **guaranteed** by [[7_Constraints#Constraints|constraints]] and [[8_Triggers#Triggers|triggers]] declared in the database and/or transactions themselves.

### Isolation
DBMS achieves isolation by **locking** and multi-version **concurrency control**.

DMBS executes transactions using a **serializable schedule**. Operations from different transactions can interleave and execute concurrently, but they are guaranteed to have the same effects as a serial schedule.

SQL Isolation levels include:
- `READ UNCOMMITTED`: can read dirty, uncommitted data. Lock and release immediately.
- `READ COMMITTED`: non-repeatable reads possible, can produce different results from reading the same data (PostgreSQL default). Only release write locks at commit.
- `REPEATABLE READ`: reads are repeatable, but may still see phantoms. Lock on all accessed data items.
- `SERIALIZABLE`: complete isolation. Lock against insertions. Anything less than this is potentially very dangerous.

> [!tip] Write skew
> An issue in Oracle's snapshot isolation, based on multi-version concurrency control. For example,
> 
> We have a constraint that the balance $B$ must be $\geq 0$. Current balance is $200$.
> 
> Transaction 1: withdraw $200$. Since $B-200 \geq 0$, withdraw can be executed.
> Before transaction 1 is finished, Transaction 2: withdraw $200$. Since $B-200\geq 0$, withdraw can be executed.
> 
> After both transactions are done, $B=-200$. To avoid this, ensure the transaction did not read any object others write and committed after it started.

### Durability
DBMS achieves durability by **logging** statements to support redo.

DMBS accesses data by bringing it into memory. By logging, it does not need to force all changes to disk at every transaction.

