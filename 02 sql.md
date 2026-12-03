# 02. SQL Basics: Interview Q&A

Sample tables used in the examples:

```
employees(emp_id, name, dept_id, salary, city)
departments(dept_id, dept_name)
```

## Basic Questions

**Q1. What is a database? What is DBMS and RDBMS?**
A database stores data in an organized way. A DBMS manages it. An RDBMS stores data in related tables (rows and columns). Examples: Oracle, MySQL, DB2, SQL Server, Teradata.

**Q2. What is SQL?**
Structured Query Language, used to store, retrieve, update, and delete data in relational databases.

**Q3. Types of SQL commands?**
- **DDL:** CREATE, ALTER, DROP, TRUNCATE
- **DML:** INSERT, UPDATE, DELETE
- **DQL:** SELECT
- **DCL:** GRANT, REVOKE
- **TCL:** COMMIT, ROLLBACK, SAVEPOINT

**Q4. Get all records from a table.**
```sql
SELECT * FROM employees;
```

**Q5. Get specific columns with a condition.**
```sql
SELECT name, salary FROM employees WHERE city = 'Pune';
```

**Q6. Sort and limit results.**
```sql
SELECT * FROM employees ORDER BY salary DESC;
SELECT * FROM employees ORDER BY salary DESC LIMIT 5;   -- MySQL
-- Oracle: WHERE ROWNUM <= 5   |  SQL Server: SELECT TOP 5 ...
```

**Q7. What is the difference between WHERE and HAVING?**
`WHERE` filters rows before grouping. `HAVING` filters groups after `GROUP BY`.

**Q8. Use of GROUP BY with aggregate functions.**
```sql
SELECT dept_id, COUNT(*) AS total, AVG(salary) AS avg_sal
FROM employees
GROUP BY dept_id
HAVING COUNT(*) > 3;
```
Aggregate functions: COUNT, SUM, AVG, MIN, MAX.

**Q9. Insert, update, delete example.**
```sql
INSERT INTO employees (emp_id, name, salary) VALUES (101, 'Amit', 25000);
UPDATE employees SET salary = 30000 WHERE emp_id = 101;
DELETE FROM employees WHERE emp_id = 101;
```
Always use `WHERE`; without it, all rows are affected.

**Q10. Difference between DELETE, TRUNCATE, and DROP?**
- `DELETE`: removes selected rows, can be rolled back, slower
- `TRUNCATE`: removes all rows, faster, usually cannot be rolled back
- `DROP`: removes the entire table (structure and data)

**Q11. What is a primary key?**
A column (or set) that uniquely identifies each row. It cannot be NULL or duplicate. One per table.

**Q12. What is a foreign key?**
A column that refers to the primary key of another table to link them (e.g., `dept_id` in employees).

**Q13. Difference between primary key and unique key?**
Both enforce uniqueness. Primary key: one per table, no NULL. Unique key: many per table, allows one NULL (in most databases).

**Q14. What is NULL? How do you check it?**
NULL means unknown or no value (not zero or blank). Use `IS NULL` / `IS NOT NULL`, not `= NULL`.

**Q15. What are LIKE and wildcards?**
```sql
SELECT * FROM employees WHERE name LIKE 'A%';   -- starts with A
SELECT * FROM employees WHERE name LIKE '%a';   -- ends with a
SELECT * FROM employees WHERE name LIKE '_m%';  -- 2nd letter m
```

**Q16. What are IN, BETWEEN, DISTINCT?**
```sql
WHERE city IN ('Pune','Nagpur')
WHERE salary BETWEEN 20000 AND 40000
SELECT DISTINCT city FROM employees;
```

## Intermediate Questions

**Q17. Explain JOINs.**
```sql
-- INNER JOIN: only matching rows
SELECT e.name, d.dept_name
FROM employees e INNER JOIN departments d ON e.dept_id = d.dept_id;

-- LEFT JOIN: all rows from left table + matches from right (NULL if none)
SELECT e.name, d.dept_name
FROM employees e LEFT JOIN departments d ON e.dept_id = d.dept_id;
```
Also: RIGHT JOIN (all from right), FULL JOIN (all from both).

**Q18. Find the second highest salary.**
```sql
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**Q19. Find duplicate records.**
```sql
SELECT name, COUNT(*) FROM employees GROUP BY name HAVING COUNT(*) > 1;
```

**Q20. What is a subquery?**
A query inside another query. Example: employees earning above average:
```sql
SELECT * FROM employees WHERE salary > (SELECT AVG(salary) FROM employees);
```

**Q21. What is an index? Why use it?**
A structure that speeds up data retrieval (like a book index). Downside: slows inserts/updates slightly and uses extra space.

**Q22. What is a view?**
A virtual table based on a SELECT query. Used for simplifying queries and restricting access.

**Q23. What are COMMIT and ROLLBACK?**
`COMMIT` saves changes permanently. `ROLLBACK` undoes uncommitted changes.

**Q24. What is normalization?**
Organizing data to reduce redundancy. 1NF (atomic values), 2NF (no partial dependency), 3NF (no transitive dependency).

**Q25. Difference between UNION and UNION ALL?**
`UNION` removes duplicates. `UNION ALL` keeps duplicates and is faster.

**Q26. What is a stored procedure?**
A saved set of SQL statements that can be executed by name, reusable and faster for repeated tasks.

**Q27. A user says the application is slow due to the database. What will you check?**
Check if the DB service is up, long-running queries, locks/blocking sessions, disk space, and connection counts. Escalate to the DBA with query details and timings.

## Quick Revision

```
SELECT FROM WHERE ORDER BY GROUP BY HAVING
COUNT SUM AVG MIN MAX
INNER JOIN / LEFT JOIN
INSERT UPDATE DELETE (always WHERE!)
Primary key, Foreign key, Index, View
DELETE vs TRUNCATE vs DROP
```