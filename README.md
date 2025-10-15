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
