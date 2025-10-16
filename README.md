# Getting Started with SQL

SQL (Structured Query Language) is a powerful language used to store, retrieve, and manage structured data. It has been around since the 1970s and remains one of the most essential tools for anyone working with data. SQL is the foundation of data retrieval, making it an essential skill for any data professional.

It’s the first step before analysis, visualization, or machine learning

There are several SQL dialects, including:

- MySQL

- PostgreSQL

- SQLite

While each has its unique functions, all share the same foundational syntax and structure — for example, using SELECT to query data.

## Structure of SQL Databases

A database is a container that holds one or more tables, similar to spreadsheets that store data in rows and columns.

### Example 
    
| id | name  | age | email                                                       |
| -- | ----- | --- | ----------------------------------------------------------- |
| 1  | Bob   | 29  | [bob@flatironschool.com](mailto:bob@flatironschool.com)     |
| 2  | James | 28  | [james@flatironschool.com](mailto:james@flatironschool.com) |
| 3  | John  | 28  | [john@flatironschool.com](mailto:john@flatironschool.com)   |


# Example SQL table schema

```sql
CREATE TABLE people (
  id INTEGER PRIMARY KEY,
  name TEXT,
  age INTEGER,
  email TEXT
);
```
SQL tables enforce data types such as INTEGER, TEXT, etc., ensuring structure and consistency beyond what a simple CSV file provides.

### Connecting to SQL Databases

You can connect to and query databases in several ways:

- Command-line Interface (CLI) – e.g. sqlite3

- Programming Languages – e.g. Python’s sqlite3 module

- Graphical Tools (GUI) – e.g. DB Browser for SQLite

Once connected, you can read, write, update, and delete data depending on your access permissions.

### Querying Data

The SELECT statement is used to retrieve data from one or more tables.

```sql
SELECT col1, col2, col3
FROM table_name
WHERE condition
LIMIT 100;
```

### Breakdown:

- SELECT → defines which columns to retrieve

- FROM → specifies the table name

- WHERE → filters records

- LIMIT → restricts the number of rows returned

### Relational Data

Unlike a single CSV, SQL databases can store multiple related tables.
The relationships between these tables are often visualized using an Entity Relationship Diagram (ERD).An ERD helps you understand how these tables are connected and how data flows between them.

### Primary & Foreign Keys

Primary Key (PK): A unique identifier for each record in a table (e.g. customer_id).

Foreign Key (FK): A reference to a primary key from another table, used to link data across tables.

This system allows databases to model real-world relationships — like matching customers to their orders or employees to their offices.

### First-step process for retrieving information from a SQLite database:

- Connecting to the database
- Viewing the list of tables
- Selecting all data from the offices table
- Viewing the column names for the offices table
- Disconnecting from the database

| Concept                | SQL Keyword       | Example                      |
| ---------------------- | ----------------- | ---------------------------- |
| Grouping rows          | `GROUP BY`        | `GROUP BY country`           |
| Counting               | `COUNT()`         | `COUNT(*)`                   |
| Minimum / Maximum      | `MIN()` / `MAX()` | `MIN(amount)`                |
| Average                | `AVG()`           | `AVG(amount)`                |
| Total                  | `SUM()`           | `SUM(amount)`                |
| Filter before grouping | `WHERE`           | `WHERE amount > 50000`       |
| Filter after grouping  | `HAVING`          | `HAVING AVG(amount) > 50000` |
| Rename columns         | `AS`              | `COUNT(*) AS customer_count` |
| Sort results           | `ORDER BY`        | `ORDER BY total_spent DESC`  |
| Limit results          | `LIMIT`           | `LIMIT 10`                   |


### Joins?

When working with relational databases like SQLite, your data is often stored in multiple tables.

A JOIN helps you combine data from two or more tables using a related column (usually a primary key and a foreign key).

### Example Usecase

- students table → has student info

- courses table → has course info

- enrollments table → links students to courses

You can join these tables to answer questions like: “Which student is taking which course?”

### INNER JOIN

An INNER JOIN returns only the rows that have matching values in both tables.
If a row in one table does not have a corresponding match in the other table, it is excluded from the result.

#### Student Table

| student_id | name  |
| ---------- | ----- |
| 1          | Alice |
| 2          | Brian |
| 3          | Carol |

#### Course Table

| course_id | student_id | course_name  |
| --------- | ---------- | ------------ |
| 101       | 1          | SQL Basics   |
| 102       | 3          | Python Intro |
| 103       | 4          | Data Science |

```sql
SELECT students.name, courses.course_name
FROM students
INNER JOIN courses
ON students.student_id = courses.student_id;

```
### Example results

| name  | course_name  |
| ----- | ------------ |
| Alice | SQL Basics   |
| Carol | Python Intro |

## Only students with a matching record in both tables appear. Brian (no course) and course_id 103 (no student) are excluded.

#### LEFT JOIN (or LEFT OUTER JOIN)

A LEFT JOIN returns all rows from the left table, and the matching rows from the right table.
If there is no match, the right table’s columns will contain NULL.

## Student Table

| student_id | name  |
| ---------- | ----- |
| 1          | Alice |
| 2          | Brian |
| 3          | Carol |

## Course Table

| course_id | student_id | course_name  |
| --------- | ---------- | ------------ |
| 101       | 1          | SQL Basics   |
| 102       | 3          | Python Intro |

```sql
SELECT students.name, courses.course_name
FROM students
LEFT JOIN courses
ON students.student_id = courses.student_id;
```

###  Output

| name  | course_name  |
| ----- | ------------ |
| Alice | SQL Basics   |
| Brian | NULL         |
| Carol | Python Intro |


### RIGHT JOIN (or RIGHT OUTER JOIN)

A RIGHT JOIN returns all rows from the right table, and the matching rows from the left table.
If there’s no match, columns from the left table will contain NULL

#### Note: SQLite doesn’t support RIGHT JOIN directly, but you can simulate it by reversing the table order in a LEFT JOIN.

```sql
SELECT students.name, courses.course_name
FROM courses
LEFT JOIN students
ON students.student_id = courses.student_id;
```
#### Output
| name  | course_name  |
| ----- | ------------ |
| Alice | SQL Basics   |
| Carol | Python Intro |
| NULL  | Data Science |

#### All courses appear — even "Data Science", which has no matching student.

### FULL OUTER JOIN

A FULL OUTER JOIN returns all rows from both tables.
Rows with no match in either table will still appear, but with NULLs where data is missing.

### SQLite doesn’t support FULL OUTER JOIN directly, but you can simulate it using UNION.

```sql
SELECT students.name, courses.course_name
FROM students
LEFT JOIN courses
ON students.student_id = courses.student_id
UNION
SELECT students.name, courses.course_name
FROM students
RIGHT JOIN courses
ON students.student_id = courses.student_id;

```

#### Output

| name  | course_name  |
| ----- | ------------ |
| Alice | SQL Basics   |
| Brian | NULL         |
| Carol | Python Intro |
| NULL  | Data Science |

#### Combines both unmatched students and unmatched courses.


#### Understanding Table Relationships in SQL

In relational databases like SQLite, relationships describe how data in one table connects to data in another.

There are three main types:

### One-to-One (1:1)
Each record in Table A corresponds to exactly one record in Table B — and vice versa.

### One-to-Many (1:N)

A record in Table A can relate to multiple records in Table B,
but each record in Table B belongs to only one record in Table A.

This is the most common relationship in databases.

##### One customer can make many orders, but each order belongs to one customer.

#### Many-to-Many (M:N)
A record in Table A can relate to many records in Table B,
and each record in Table B can relate to many records in Table A.

A product can appear in many orders. An order can contain many products.

### Considerations for joining/relationship

- Which tables am I joining?
- What column connects them? (This is your key — usually a Primary Key ↔ Foreign Key relationship.)
- What question am I answering?

#### Subquery?

A subquery (also called an inner query or nested query) is a query inside another query.

It’s used when:

- You need a value that comes from another table or query.

- You want to filter, calculate, or summarize data before using it in the main query.