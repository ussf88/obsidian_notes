# SQL Foundations
## Basic SQL Commands

Common commands used in SQL:

SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP, TRUNCATE, BEGIN, COMMIT, ROLLBACK, SAVEPOINT, GRANT, REVOKE.

---

## SQL Sub-Languages Categories

### 1. Data Definition Language (DDL) 🏗️

DDL commands are used to **define or modify the structure** of database objects (like tables, indexes, and schemas). These commands are **auto-committed**, meaning changes are permanent and cannot be undone via `ROLLBACK`.

| **Command**    | **Purpose**                                                                              | **Example**                            |
| -------------- | ---------------------------------------------------------------------------------------- | -------------------------------------- |
| **`CREATE`**   | To build new objects in the database.                                                    | `CREATE TABLE Employees (...)`         |
| **`ALTER`**    | To modify the structure of an existing object (e.g., add or drop a column).              | `ALTER TABLE Employees ADD Salary INT` |
| **`DROP`**     | To completely delete an entire object (and all its data).                                | `DROP TABLE Employees`                 |
| **`TRUNCATE`** | To remove **all records** from a table efficiently, but keep the table structure intact. | `TRUNCATE TABLE Employees`             |

#### ❓ Why is TRUNCATE a DDL?

Because TRUNCATE modifies table **metadata**, not row-by-row data. It is considered DDL because it:

1. **Resets the identity counter** (modifies the table’s internal metadata).
    
2. **Deallocates all data pages at once** (not row-by-row like DELETE).
    
3. **Is auto-committed** (cannot rollback in many DBs, though SQL Server allows it within a transaction block).
    

### 2. Data Manipulation Language (DML) ✍️

DML commands are used to **manipulate the data** (rows) stored within the database objects (tables). These commands are **not auto-committed** and can be rolled back using TCL commands.

| **Command**  | **Purpose**                                    | **Example**                            |
| ------------ | ---------------------------------------------- | -------------------------------------- |
| **`INSERT`** | To add new rows/records into a table.          | `INSERT INTO Employees VALUES (...)`   |
| **`UPDATE`** | To modify existing data within a table's rows. | `UPDATE Employees SET Salary = 50000`  |
| **`DELETE`** | To remove specific rows/records from a table.  | `DELETE FROM Employees WHERE ID = 101` |

### 3. Data Query Language (DQL) 🔍

DQL is technically a subset of DML, but it's often listed separately because its primary function is strictly **data retrieval**, not modification.

|**Command**|**Purpose**|**Example**|
|---|---|---|
|**`SELECT`**|To fetch data from the database.|`SELECT Name, Salary FROM Employees`|

### 4. Data Control Language (DCL) 🔒

DCL commands manage the **rights, permissions, and access** of users to the database and its objects.

|**Command**|**Purpose**|**Example**|
|---|---|---|
|**`GRANT`**|To give a user specific access privileges.|`GRANT SELECT ON Employees TO UserA`|
|**`REVOKE`**|To remove access privileges from a user.|`REVOKE INSERT ON Employees FROM UserA`|

### 5. Transaction Control Language (TCL) 🔄

TCL commands are used to **manage the changes** made by DML statements, ensuring data consistency and integrity by grouping them into logical units called transactions.

|**Command**|**Purpose**|**Example**|
|---|---|---|
|**`COMMIT`**|To make all changes made during the current transaction permanent.|`COMMIT`|
|**`ROLLBACK`**|To undo all changes made during the current transaction and revert the database to the last `COMMIT`.|`ROLLBACK`|
|**`SAVEPOINT`**|To temporarily save a transaction up to a certain point, allowing for partial rollback.|`SAVEPOINT S1`|

---

# Joins

A JOIN combines rows from two tables based on a relationship.

![Image de SQL joins Venn diagram](https://encrypted-tbn2.gstatic.com/licensed-image?q=tbn:ANd9GcRJQKTKzFeQB8OhJ7hS-zYZ9EAhEP0mfJOJExT5knsHpPY8S3LtxH_muyrR7qnwSJBau5HLEl8PaVqdtll_2abeKqOu6BdANz-W19LW0qQ_1HuzVto)



### ⭐ 2️⃣ INNER JOIN (Most used)

- **What it returns:** Only **matching rows** between both tables.
    

### LEFT JOIN (Very Important)

- **What it returns:** All rows from the LEFT table + matching rows from the RIGHT table.
    
- Returns **NULL** when the right side doesn’t match.
    

### RIGHT JOIN

- Same as LEFT JOIN, but reversed.
    
- **Interview explanation:** "RIGHT JOIN keeps all rows from the right table and matching ones from the left."
    

### FULL OUTER JOIN

- **What it returns:** All rows from both tables (matches + non-matches). Returns NULL where data is missing on either side.
    

### CROSS JOIN

- **What it returns:** **Every combination** of rows from both tables (Cartesian product).
    
- _Example:_ If table A has 10 rows and table B has 4 rows → 40 rows.
    

### SELF JOIN

- **What it does:** Joins a table with itself (useful for hierarchical data like Employees and Managers).
    

---
![[Pasted image 20261218021118.png]]
## ⚠️ LEFT JOIN — WHERE vs ON

_This concept is frequently asked in interviews._

**Scenario:** We want all users, even if they have no orders.

### ❌ Wrong (filters kill the LEFT JOIN)

SQL

```
SELECT * FROM Users u
LEFT JOIN Orders o ON u.Id = o.UserId
WHERE o.Status = 'PAID';
```

This turns your LEFT JOIN → **INNER JOIN** because rows where Order is `NULL` are removed by the `WHERE` clause.

### ✔ Correct

SQL

```
SELECT * FROM Users u
LEFT JOIN Orders o ON u.Id = o.UserId AND o.Status = 'PAID';
```

### ✔ Interview Sentence

> "Filters inside `ON` keep NULL rows. Filters in `WHERE` remove NULL rows and convert a LEFT JOIN to an INNER JOIN."

**Why?** In a left join, if the condition after `ON` fails, it still includes the left row but with NULLs in the right side. However, a `WHERE` clause applies to the final result set, so filtering on a right-side column (checking for 'PAID') eliminates the rows containing NULLs.

---

# Transactions & ACID Properties

A transaction is a sequence of one or more SQL statements executed as a single, indivisible whole.

- Even a simple, single `UPDATE` or `INSERT` command without an explicit `BEGIN TRANSACTION` is treated by SQL Server as an **implicit transaction**.
    
- By default, if another session tries to **read** that same data (via a `SELECT`), it will **wait** until the implicit transaction is finished to ensure it only reads committed data.
    

## ACID Properties

### 1. Atomicity

Everything succeeds or everything is rolled back (No half-updates).

- **Example:** Transfer $100 from Account A to Account B.
    
    1. `UPDATE Accounts SET Balance = Balance - 100 WHERE ID = 'A';`
        
    2. _(System crash occurs here)_
        
    3. `UPDATE Accounts SET Balance = Balance + 100 WHERE ID = 'B';`
        
- **Outcome:** When the server restarts, the database performs a **ROLLBACK**. Account A's balance is restored.
    

### 2. Consistency

The database must stay valid; constraints are never broken.

- **Example:** Insert an order linked to a non-existent customer (`CustomerID 999`).
    
- **Outcome:** If a Foreign Key constraint exists, the transaction **fails and rolls back** immediately.
    

### 3. Isolation

One transaction cannot interfere with others.

- **Scenario:** Transaction 1 updates a salary but hasn't committed. Transaction 2 runs a report.
    
- **Without Isolation:** Transaction 2 might read uncommitted data (**Dirty Read**).
    
- **With Isolation:** SQL Server prevents Transaction 2 from reading until Transaction 1 commits.
    

#### The `NOLOCK` Hint

The `WITH (NOLOCK)` hint bypasses default locking (equivalent to `READ UNCOMMITTED`).

- **Effect:** Allows reading uncommitted data (Dirty Reads).
    
- **When to use:** Non-critical reports on large tables to avoid blocking.
    
- **When NOT to use:** Financial systems or where data accuracy is critical.
    

### 4. Durability

After `COMMIT`, data is saved even if the server crashes.

- **Outcome:** Changes are recorded in the **Transaction Log** before the commit is acknowledged. On restart, the database uses the log to **REDO** changes if necessary.
    

## Transaction Code & Error Handling



```sql
-- Start the transaction block
BEGIN TRANSACTION
BEGIN TRY -- @@TRANCOUNT increases by 1
   
    -- ... SQL Operations ...

    COMMIT TRANSACTION; -- @@TRANCOUNT decreases by 1
END TRY
BEGIN CATCH
    -- If any error occurred in the TRY block, ROLLBACK the transaction
    IF @@TRANCOUNT > 0
        ROLLBACK TRANSACTION;
END CATCH
```

### Savepoints

Savepoints act like checkpoints inside a transaction.


```sql
BEGIN TRANSACTION
BEGIN TRY
    INSERT INTO Users (UserName, Email)
    VALUES (@NewUserName, @NewUserEmail);
    SET @NewUserID = SCOPE_IDENTITY();

    SAVE TRANSACTION UserCreated; -- Checkpoint created

    INSERT INTO UserPhotos (UserID, PhotoURL)
    VALUES (@NewUserID, @PhotoURL);

    COMMIT TRANSACTION;
    SELECT 'Transaction Succeeded: User and Photo created.' AS Status;
END TRY
BEGIN CATCH
    IF XACT_STATE() = -1 -- -1 means the transaction is doomed (uncommitable)
    BEGIN
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION; -- Rollback everything
        SELECT 'Transaction FAILED (Severe Error): Everything rolled back.' AS Status;
    END
    ELSE IF XACT_STATE() = 1 -- 1 means the transaction is still active
    BEGIN
        ROLLBACK TRANSACTION UserCreated; -- Partial rollback
        COMMIT TRANSACTION;
        SELECT 'Transaction SUCCEEDED (Partial): User created, but Photo FAILED.' AS Status;
    END
    ELSE
    BEGIN
        SELECT 'Transaction failed due to unknown state.' AS Status;
    END
END CATCH
```

### Important System Variables

|**Function**|**What it Measures**|**Possible Return Values**|**Purpose**|
|---|---|---|---|
|**`@@TRANCOUNT`**|**Transaction Count:** Number of active `BEGIN TRANSACTION` statements.|Integer $\ge 0$.|Ensures you only call `COMMIT` or `ROLLBACK` when a transaction is logically open.|
|**`XACT_STATE()`**|**Transaction Committability State:** Status of viability.|**1** (Committable), **0** (None), **-1** (Doomed).|Essential for checking if the transaction is still salvageable after an error.|

---

# Isolation Levels

Isolation levels control **how transactions interact** when they run at the same time.

|**Isolation Level**|**Dirty Read Protection**|**Non-Repeatable Read Protection**|**Phantom Read Protection**|**Performance**|**Interview Sentence**|
|---|---|---|---|---|---|
|**1. READ UNCOMMITTED**|**No**|No|No|Highest|_“Allows dirty reads; no locks. Fastest but unsafe.”_|
|**2. READ COMMITTED**|**Yes**|No|No|High (Default)|_“Prevents dirty reads using shared locks; default in SQL Server.”_|
|**3. REPEATABLE READ**|Yes|**Yes**|No|Moderate|_“Prevents non-repeatable reads by locking read rows.”_|
|**4. SNAPSHOT**|Yes|**Yes**|**Yes**|High|_“Uses row-versioning so readers don’t block writers; prevents all read anomalies.”_|
|**5. SERIALIZABLE**|Yes|Yes|**Yes**|Lowest|_“Most restrictive; prevents all anomalies with range locks.”_|

---

# Indexing

An index speeds up searches by creating a sorted structure that SQL Server can look up efficiently instead of scanning the whole table.

### Performance Impact

- **Indexes HELP:** `WHERE` filters, `JOIN`s, `ORDER BY`, `GROUP BY`, Range searches (`>=`, `BETWEEN`).
    
- **Indexes SLOW DOWN:** `INSERT`, `UPDATE`, `DELETE` (because the index must be updated).
    

### SQL Server Index Recap

| **Concept**             | **Definition**                                                                 | **SQL Keyword**             | **Trade-offs**                                                        |
| ----------------------- | ------------------------------------------------------------------------------ | --------------------------- | --------------------------------------------------------------------- |
| **Clustered Index**     | Determines the **physical order** of data on disk. Leaf level **is** the data. | `CREATE CLUSTERED INDEX`    | Only one per table. Inserts/updates can be slower due to page splits. |
| **Non-Clustered Index** | Separate structure. Leaf level holds a **pointer** to the data.                | `CREATE NONCLUSTERED INDEX` | Lookups often require a "Key Lookup" (double read).                   |
| **Covering Index**      | A non-clustered index that includes **all** columns needed by a query.         | `INCLUDE` clause            | Increases storage size and update time.                               |
| **Unique Index**        | Enforces **data integrity** (no duplicates).                                   | `UNIQUE`                    | Requires a check on every insert/update.                              |
| **Full-Text Index**     | For complex **linguistic/pattern** matching in text.                           | `CREATE FULLTEXT INDEX`     | Not suitable for standard lookups.                                    |
| **Hash Index**          | For absolute fastest **equality searches**.                                    | (Memory-optimized only)     | Cannot be used for ranges or sorting.                                 |

SQL

```
-- Example: Covering Index
CREATE NONCLUSTERED INDEX IX_Cover_Orders
ON Orders (CustomerID)
INCLUDE (OrderDate, TotalAmount);
```

---

# Constraints

|**Constraint**|**Purpose**|**Rules**|**Index Created (Default)**|
|---|---|---|---|
|**PRIMARY KEY** (PK)|Uniquely identifies each record.|**Unique** + **Not Null**.|**Unique Clustered Index**|
|**FOREIGN KEY** (FK)|Enforces referential integrity.|Links child column to parent PK.|None (but recommended)|
|**UNIQUE** (UQ)|Ensures distinct values.|Allows one `NULL`.|**Unique Non-Clustered Index**|
|**NOT NULL**|Prevents empty values.|Column cannot be `NULL`.|None|
|**CHECK** (CK)|Enforces conditions.|e.g., `Salary >= 0`.|None|
|**DEFAULT**|Provides a default value.|Applied on `INSERT` if omitted.|None|

---

# Execution Plans

An execution plan shows how SQL Server reads tables, joins data, and processes filters. It reads **Right to Left** (Right = First operations, Left = Final results).

### Key Operators

1. **Index Seek:** SQL Server jumped directly to needed rows (Good).
    
2. **Index Scan:** SQL Server read the entire index (Slower). ??
    
3. **Table Scan:** SQL Server read ALL rows (Very slow on large tables).
    
    - _Causes:_ No index, Function on column, Low selectivity.
        
4. **Key Lookup:** Used a non-clustered index but had to go fetch missing columns from the clustered index.
    

---

# Order of Execution

SQL does **not** run a query in the order you write it.

|**Logical Order**|**Clause**|
|---|---|
|1|`FROM` (Build dataset)|
|2|`ON`|
|3|`JOIN`|
|4|`WHERE` (Filter)|
|5|`GROUP BY`|
|6|`HAVING`|
|7|`SELECT`|
|8|`DISTINCT`|
|9|`ORDER BY`|
|10|`LIMIT` / `OFFSET`|

---

# SQL Server-Specific Features

- **Identity columns vs Sequences:** Auto-incrementing values.
    
- **Temp Tables vs Table Variables:** Temp tables exist in `tempdb`; useful for sessions.
    
- **CTEs:** Temporary result set valid only for the next `SELECT`.
    

### Window Functions

Performs a calculation **across a set of rows** related to the current row without grouping.

**The `OVER` Clause:**

1. **Defines the Window:** Specifies the rows to operate on.
    
2. **No Grouping:** Returns aggregate results alongside individual rows.
    

**Components:**

- `PARTITION BY`: Divides rows into groups.
    
- `ORDER BY`: Specifies order within the partition (Mandatory for Ranking).
    
- `ROWS/RANGE`: Defines the "frame".
    

#### Ranking Functions

|**Feature**|**ROW_NUMBER()**|**RANK()**|**DENSE_RANK()**|
|---|---|---|---|
|**Tie Handling**|**Ignores ties.**|**Recognizes ties.**|**Recognizes ties.**|
|**Sequence**|Always sequential (1, 2, 3, 4...).|Skips rank after tie (1, 2, **2**, **4**...).|No gaps (1, 2, **2**, **3**...).|
|**Use Case**|Pagination / Unique ID.|Position ranking.|Distinct group counting.|

- **Tie determination:** Based on the mandatory `ORDER BY` columns.
    
- **NTILE(N):** Divides the result into `N` approximately equal buckets.
    

---

# Stored Procedures vs Functions

### Stored Procedure

SQL code saved in the database, executed via `EXEC`.

- **Returning Values:** Can use `RETURN` for status codes or `OUTPUT` parameters for data.
    

SQL

```
-- Returning Values with RETURN
CREATE PROCEDURE CheckStock (@ProductId INT) AS 
BEGIN
     IF EXISTS (SELECT 1 FROM Stock WHERE ProductId = @ProductId)
          RETURN 1;
     RETURN 0;
END
```

### 🚀 Comparison (Very Important)

|**Feature**|**Stored Procedure**|**Function**|
|---|---|---|
|**Returns**|Nothing, Scalar, or Multiple Rows|Must return a value (Scalar or Table)|
|**Side effects**|Can modify data (DML allowed)|❌ Cannot modify data|
|**Transactions**|Allowed|❌ Not allowed|
|**Usage**|Execute with `EXEC`|Used inside `SELECT` / `FROM`|
|**Error handling**|`TRY/CATCH` allowed|No `TRY/CATCH` in older T-SQL|

---

# Performance Optimization

_How to differentiate yourself in an interview._

### ✔ Diagnostics

- Read execution plans (Seek vs Scan).
    
- Identify **Bottlenecks**: Missing indexes, Implicit conversions, Cardinality issues.
    

### ✔ Anti-Patterns to Avoid

- Storing JSON strings instead of normalized data.
    
- Using `TEXT`/`NTEXT` (deprecated).
    
- Using cursors unnecessarily.
    
- Calculations inside `JOIN` conditions.
    
- `SELECT *` in production.
    

### ✔ Real-World Scenarios

- **Slow Query:** Check execution plan, missing indexes, or recent data volume changes.
    
- **Deadlocks:** Check transaction order and isolation levels.
    
- **Locking:** Consider `READ COMMITTED SNAPSHOT` or `NOLOCK` (with caution).