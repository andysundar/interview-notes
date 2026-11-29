# SQL Interview Revision Notes

## Table of Contents
1. [Database Fundamentals](#database-fundamentals)
2. [SQL Command Types](#sql-command-types)
3. [Keys and Constraints](#keys-and-constraints)
4. [Joins](#joins)
5. [Normalization](#normalization)
6. [Indexes](#indexes)
7. [Transactions and ACID](#transactions-and-acid)
8. [Advanced Queries](#advanced-queries)
9. [Performance Optimization](#performance-optimization)
10. [Database Objects](#database-objects)

---

## Database Fundamentals

### DBMS vs RDBMS

**DBMS (Database Management System)**
- Stores data as files
- No relationship between data
- Limited data integrity
- Examples: File systems, XML databases

**RDBMS (Relational Database Management System)**
- Stores data in tables with rows and columns
- Supports relationships between tables
- Strong data integrity through constraints
- Examples: MySQL, PostgreSQL, Oracle, SQL Server, DB2

### SQL Definition
SQL (Structured Query Language) is a standard language for managing and manipulating relational databases. It enables:
- Creating and modifying database structures
- Inserting, updating, and deleting data
- Querying and retrieving data
- Controlling access and security

---

## SQL Command Types

```mermaid
graph TD
    A[SQL Commands] --> B[DDL - Data Definition Language]
    A --> C[DML - Data Manipulation Language]
    A --> D[DCL - Data Control Language]
    A --> E[TCL - Transaction Control Language]
    
    B --> B1[CREATE]
    B --> B2[ALTER]
    B --> B3[DROP]
    B --> B4[TRUNCATE]
    
    C --> C1[SELECT]
    C --> C2[INSERT]
    C --> C3[UPDATE]
    C --> C4[DELETE]
    
    D --> D1[GRANT]
    D --> D2[REVOKE]
    
    E --> E1[COMMIT]
    E --> E2[ROLLBACK]
    E --> E3[SAVEPOINT]
```

### Command Categories

**DDL (Data Definition Language)**
- CREATE: Create database objects
- ALTER: Modify existing structures
- DROP: Delete database objects
- TRUNCATE: Remove all rows from table (cannot be rolled back)

**DML (Data Manipulation Language)**
- SELECT: Retrieve data
- INSERT: Add new records
- UPDATE: Modify existing records
- DELETE: Remove records (can be rolled back)

**DCL (Data Control Language)**
- GRANT: Give privileges to users
- REVOKE: Remove privileges from users

**TCL (Transaction Control Language)**
- COMMIT: Save changes permanently
- ROLLBACK: Undo changes
- SAVEPOINT: Set transaction savepoint

---

## Keys and Constraints

### Types of Keys

```mermaid
graph LR
    A[Database Keys] --> B[Primary Key]
    A --> C[Foreign Key]
    A --> D[Unique Key]
    A --> E[Composite Key]
    A --> F[Candidate Key]
    A --> G[Super Key]
    
    B --> B1[Unique + Not Null]
    C --> C1[References Primary Key]
    D --> D1[Unique values allowed]
    E --> E1[Multiple columns as key]
```

### Key Definitions

**Primary Key**
- Uniquely identifies each record
- Cannot contain NULL values
- Only one per table
- Automatically creates clustered index

**Foreign Key**
- Links two tables together
- References primary key of another table
- Maintains referential integrity
- Can contain NULL values

**Unique Key**
- Ensures all values are unique
- Allows one NULL value
- Multiple unique keys per table

**Composite Key**
- Combination of two or more columns
- Together they uniquely identify a record

### Constraints

**NOT NULL**: Column cannot have NULL values
**UNIQUE**: All values must be unique
**PRIMARY KEY**: Combination of NOT NULL and UNIQUE
**FOREIGN KEY**: Ensures referential integrity
**CHECK**: Validates data based on condition
**DEFAULT**: Assigns default value if none provided

---

## Joins

```mermaid
graph TB
    A[SQL Joins] --> B[INNER JOIN]
    A --> C[LEFT JOIN]
    A --> D[RIGHT JOIN]
    A --> E[FULL OUTER JOIN]
    A --> F[CROSS JOIN]
    A --> G[SELF JOIN]
    
    B --> B1[Returns matching records from both tables]
    C --> C1[All from left + matching from right]
    D --> D1[All from right + matching from left]
    E --> E1[All records from both tables]
    F --> F1[Cartesian product of both tables]
    G --> G1[Table joined with itself]
```

### Join Examples

**INNER JOIN**
```sql
SELECT o.order_id, c.customer_name
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id;
```

**LEFT JOIN**
```sql
SELECT c.customer_name, o.order_id
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id;
```

**FULL OUTER JOIN**
```sql
SELECT c.customer_name, o.order_id
FROM customers c
FULL OUTER JOIN orders o ON c.customer_id = o.customer_id;
```

---

## Normalization

```mermaid
graph TD
    A[Normalization Process] --> B[1NF - First Normal Form]
    B --> C[2NF - Second Normal Form]
    C --> D[3NF - Third Normal Form]
    D --> E[BCNF - Boyce-Codd Normal Form]
    
    B --> B1[Eliminate repeating groups]
    B --> B2[Atomic values only]
    
    C --> C1[Remove partial dependencies]
    C --> C2[All non-key attributes fully dependent on primary key]
    
    D --> D1[Remove transitive dependencies]
    D --> D2[Non-key attributes depend only on primary key]
    
    E --> E1[Every determinant is a candidate key]
```

### Normalization Forms

**First Normal Form (1NF)**
- Each column contains atomic values
- No repeating groups
- Each record is unique

**Second Normal Form (2NF)**
- Must be in 1NF
- No partial dependencies
- All non-key attributes fully dependent on primary key

**Third Normal Form (3NF)**
- Must be in 2NF
- No transitive dependencies
- Non-key attributes depend only on primary key

**Denormalization**
- Intentionally introducing redundancy
- Improves read performance
- Used in data warehouses and reporting systems

---

## Indexes

### Index Types

```mermaid
graph LR
    A[Indexes] --> B[Clustered Index]
    A --> C[Non-Clustered Index]
    A --> D[Unique Index]
    A --> E[Composite Index]
    
    B --> B1[Determines physical order]
    B --> B2[One per table]
    
    C --> C1[Separate structure]
    C --> C2[Multiple per table]
    
    D --> D1[Ensures uniqueness]
    
    E --> E1[Index on multiple columns]
```

### Index Concepts

**Clustered Index**
- Determines physical storage order
- Only one per table
- Automatically created on primary key
- Faster for range queries

**Non-Clustered Index**
- Separate structure from data
- Contains pointers to actual data
- Multiple allowed per table
- Good for specific column searches

**When to Use Indexes**
- Columns used in WHERE clauses
- Columns used in JOIN conditions
- Columns used in ORDER BY
- Foreign key columns

**When Not to Use Indexes**
- Small tables
- Columns with frequent updates
- Columns with low cardinality
- Tables with heavy insert/update operations

---

## Transactions and ACID

```mermaid
graph TB
    A[ACID Properties] --> B[Atomicity]
    A --> C[Consistency]
    A --> D[Isolation]
    A --> E[Durability]
    
    B --> B1[All or nothing execution]
    C --> C1[Database remains in valid state]
    D --> D1[Concurrent transactions isolated]
    E --> E1[Changes persist after commit]
```

### ACID Properties

**Atomicity**
- Transaction is treated as single unit
- Either all operations succeed or all fail
- Rollback on failure

**Consistency**
- Database moves from one valid state to another
- All constraints are maintained
- Data integrity preserved

**Isolation**
- Concurrent transactions don't interfere
- Multiple isolation levels available
- Prevents dirty reads, phantom reads

**Durability**
- Committed changes are permanent
- Survives system crashes
- Changes written to permanent storage

### Isolation Levels

**READ UNCOMMITTED**: Lowest isolation, dirty reads possible
**READ COMMITTED**: Prevents dirty reads
**REPEATABLE READ**: Prevents dirty and non-repeatable reads
**SERIALIZABLE**: Highest isolation, prevents all concurrency issues

---

## Advanced Queries

### Subqueries

**Scalar Subquery**: Returns single value
```sql
SELECT name FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

**Correlated Subquery**: References outer query
```sql
SELECT e1.name, e1.salary
FROM employees e1
WHERE e1.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department = e1.department
);
```

### Window Functions

```sql
SELECT 
    employee_id,
    department,
    salary,
    AVG(salary) OVER (PARTITION BY department) as dept_avg,
    RANK() OVER (ORDER BY salary DESC) as salary_rank,
    ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) as dept_rank
FROM employees;
```

**Common Window Functions**
- ROW_NUMBER(): Unique sequential number
- RANK(): Rank with gaps for ties
- DENSE_RANK(): Rank without gaps
- LEAD()/LAG(): Access next/previous row
- FIRST_VALUE()/LAST_VALUE(): First/last in window

### Set Operations

```mermaid
graph LR
    A[Set Operations] --> B[UNION]
    A --> C[UNION ALL]
    A --> D[INTERSECT]
    A --> E[EXCEPT/MINUS]
    
    B --> B1[Combines results, removes duplicates]
    C --> C1[Combines results, keeps duplicates]
    D --> D1[Returns common rows]
    E --> E1[Returns rows in first, not in second]
```

### Common Table Expressions (CTE)

```sql
WITH DepartmentSales AS (
    SELECT 
        department_id,
        SUM(sales) as total_sales
    FROM sales
    GROUP BY department_id
)
SELECT 
    d.department_name,
    ds.total_sales
FROM DepartmentSales ds
JOIN departments d ON ds.department_id = d.department_id
WHERE ds.total_sales > 100000;
```

---

## Performance Optimization

### Query Optimization Techniques

```mermaid
graph TB
    A[Query Optimization] --> B[Indexing Strategy]
    A --> C[Query Rewriting]
    A --> D[Execution Plan Analysis]
    A --> E[Statistics Updates]
    
    B --> B1[Create appropriate indexes]
    B --> B2[Remove unused indexes]
    
    C --> C1[Avoid SELECT *]
    C --> C2[Use EXISTS instead of IN]
    C --> C3[Minimize subqueries]
    
    D --> D1[Use EXPLAIN]
    D --> D2[Identify bottlenecks]
    
    E --> E1[Update table statistics]
    E --> E2[Analyze query patterns]
```

### Best Practices

**1. Avoid SELECT ***
- Specify only needed columns
- Reduces data transfer and memory usage

**2. Use WHERE Instead of HAVING**
- WHERE filters before grouping
- HAVING filters after grouping
- WHERE is generally faster

**3. Avoid Functions on Indexed Columns**
```sql
-- Bad
SELECT * FROM orders WHERE YEAR(order_date) = 2024;

-- Good
SELECT * FROM orders 
WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01';
```

**4. Use EXISTS Instead of IN for Subqueries**
```sql
-- Better performance
SELECT * FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

**5. Proper JOIN Order**
- Join smaller tables first
- Use proper join types
- Filter early in the query

**6. Limit Result Sets**
- Use LIMIT/TOP when appropriate
- Implement pagination
- Fetch only required data

### EXPLAIN/Execution Plans

```sql
EXPLAIN SELECT * FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE o.order_date >= '2024-01-01';
```

**Key Metrics to Check**
- Table scan vs index scan
- Number of rows examined
- Join algorithm used
- Sort operations
- Temporary table usage

---

## Database Objects

### Views

```sql
CREATE VIEW active_customers AS
SELECT customer_id, customer_name, email
FROM customers
WHERE status = 'active';
```

**Benefits of Views**
- Security: Hide sensitive columns
- Simplicity: Abstract complex queries
- Consistency: Standardize data access

### Stored Procedures

```sql
CREATE PROCEDURE GetCustomerOrders(IN cust_id INT)
BEGIN
    SELECT * FROM orders
    WHERE customer_id = cust_id
    ORDER BY order_date DESC;
END;
```

**Advantages**
- Reusability
- Performance: Precompiled execution
- Security: Controlled data access
- Reduced network traffic

### Triggers

```sql
CREATE TRIGGER update_last_modified
BEFORE UPDATE ON customers
FOR EACH ROW
SET NEW.last_modified = NOW();
```

**Trigger Types**
- BEFORE INSERT/UPDATE/DELETE
- AFTER INSERT/UPDATE/DELETE
- INSTEAD OF (for views)

### Functions

**Scalar Functions**: Return single value
**Table-Valued Functions**: Return table
**Aggregate Functions**: SUM, AVG, COUNT, MIN, MAX

---

## Key Differences Summary

### DELETE vs TRUNCATE vs DROP

| Operation | DELETE | TRUNCATE | DROP |
|-----------|--------|----------|------|
| Type | DML | DDL | DDL |
| Rollback | Yes | No | No |
| WHERE clause | Yes | No | No |
| Speed | Slower | Faster | Fastest |
| Triggers | Activated | Not activated | Not activated |
| Result | Removes rows | Removes all rows | Removes table |

### WHERE vs HAVING

| WHERE | HAVING |
|-------|--------|
| Filters before GROUP BY | Filters after GROUP BY |
| Cannot use aggregate functions | Can use aggregate functions |
| Filters individual rows | Filters grouped results |
| Executed first | Executed after grouping |

---

## Pattern Matching

### LIKE Operator
- % : Matches zero or more characters
- _ : Matches exactly one character

```sql
-- Names starting with 'A'
SELECT * FROM customers WHERE name LIKE 'A%';

-- Names with 'a' as second character
SELECT * FROM customers WHERE name LIKE '_a%';
```

### Regular Expressions (Database Specific)
- MySQL: REGEXP, RLIKE
- PostgreSQL: ~, ~*, SIMILAR TO
- Oracle: REGEXP_LIKE

---

## Common Interview Scenarios

### Finding Duplicates
```sql
SELECT email, COUNT(*) as count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

### Finding Nth Highest Salary
```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 2; -- 3rd highest
```

### Running Total
```sql
SELECT 
    date,
    amount,
    SUM(amount) OVER (ORDER BY date) as running_total
FROM sales;
```

### Self Join Example
```sql
-- Find employees and their managers
SELECT 
    e.name as employee,
    m.name as manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;
```

---

## Quick Reference: SQL Functions

### Aggregate Functions
- COUNT(): Number of rows
- SUM(): Total sum
- AVG(): Average value
- MIN()/MAX(): Minimum/Maximum value
- GROUP_CONCAT(): Concatenate values

### String Functions
- CONCAT(): Concatenate strings
- SUBSTRING(): Extract substring
- UPPER()/LOWER(): Change case
- TRIM(): Remove spaces
- LENGTH(): String length
- REPLACE(): Replace substring

### Date Functions
- NOW()/CURRENT_TIMESTAMP: Current datetime
- CURDATE(): Current date
- DATE_ADD()/DATE_SUB(): Add/subtract dates
- DATEDIFF(): Difference between dates
- EXTRACT(): Extract part of date

### Numeric Functions
- ROUND(): Round number
- CEIL()/FLOOR(): Round up/down
- ABS(): Absolute value
- POWER(): Power function
- MOD(): Modulo operation