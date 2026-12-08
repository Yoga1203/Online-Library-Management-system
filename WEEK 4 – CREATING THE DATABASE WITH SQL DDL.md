# Online Library Management System – Week 4

## Week 4 – Implementing SQL Data Manipulation Commands

### 1. Introduction to DML

DML (Data Manipulation Language) is used to manage the data stored inside database tables.

The main DML commands are:

- **INSERT:** Adds new records into a table.
- **UPDATE:** Modifies existing records.
- **DELETE:** Removes records from a table.
- **SELECT:** Retrieves information from database tables.

These commands help users add, modify, remove and view library information.

### 2. INSERT Command

The INSERT command is used to add new records into a table.

**Syntax:**

```sql
INSERT INTO table_name (column1, column2, column3)
VALUES (value1, value2, value3);
```

**Example:**

```sql
INSERT INTO CATEGORY (category_id, category_name, description)
VALUES (2, 'Science', 'Books related to science and technology');

INSERT INTO AUTHOR (author_id, author_name, biography)
VALUES (2, 'R. Sharma', 'Author of educational books');

INSERT INTO PUBLISHER (publisher_id, publisher_name)
VALUES (2, 'ABC Publications');
```

**Expected Output:**

```text
1 row created.
```

Each successful INSERT statement adds one record to the specified table.

### 3. UPDATE Command

The UPDATE command is used to modify existing records in a table.

**Syntax:**

```sql
UPDATE table_name
SET column_name = new_value
WHERE condition;
```

**Example:**

```sql
UPDATE BOOK
SET available_copies = 8
WHERE book_id = 102;
```

**Expected Output:**

```text
1 row updated.
```

The available copy count of the book with ID 102 is changed to 8.

**Note:** Always use the WHERE clause when you want to update a particular record. Without it, all records in the table may be updated.

### 4. DELETE Command

The DELETE command is used to remove existing records from a table.

**Syntax:**

```sql
DELETE FROM table_name
WHERE condition;
```

**Example:**

```sql
DELETE FROM MEMBER
WHERE member_id = 106;
```

**Expected Output:**

```text
1 row deleted.
```

The member record with ID 106 is deleted if it exists and is not referenced by another table.

**Note:** If a member is referenced in the BOOK_ISSUE table, the database may prevent deletion because of a foreign-key constraint.

### 5. SELECT, WHERE and ORDER BY

The SELECT command retrieves data from one or more database tables.

The WHERE clause filters records based on a condition, while ORDER BY arranges the retrieved records.

**Example:**

```sql
SELECT book_id, title, price
FROM BOOK
WHERE price > 400
ORDER BY price ASC;
```

**Explanation:**

- SELECT specifies the columns to display.
- FROM identifies the table.
- WHERE retrieves books whose price is greater than 400.
- ORDER BY sorts the results by price.
- ASC sorts the values in ascending order.
- DESC sorts the values in descending order.

**Example using DESC:**

```sql
SELECT member_id, member_name
FROM MEMBER
ORDER BY member_name DESC;
```

This query displays member details in descending alphabetical order.

### 6. Arithmetic Expressions

Arithmetic expressions are used to perform mathematical calculations on column values in a SELECT statement.

The arithmetic operators are:

- `+` – Addition
- `-` – Subtraction
- `*` – Multiplication
- `/` – Division

**Example:**

```sql
SELECT title, price, price * 0.15 AS discount_amount
FROM BOOK;
```

**Explanation:**

This query calculates 15% of the price of each book and displays it as `discount_amount`.

The calculation is performed only for displaying the result. It does not modify the original price stored in the BOOK table.

### 7. CASE Expression

The CASE expression is used to display different values based on specified conditions.

**Example:**

```sql
SELECT title,
       available_copies,
       CASE
           WHEN available_copies > 0 THEN 'In Stock'
           ELSE 'Out of Stock'
       END AS book_status
FROM BOOK;
```

**Explanation:**

- If available_copies is greater than 0, the result displays 'In Stock'.
- Otherwise, it displays 'Out of Stock'.

The CASE expression helps display book availability in an understandable format without changing the stored data.

### 8. Substitution Variables in SQL*Plus

Substitution variables are used to accept input values from users while executing SQL statements in SQL*Plus.

The ampersand (`&`) symbol is used to request a value during execution.

**Example 1:**

```sql
SELECT book_id, title
FROM BOOK
WHERE category_id = &category_id;
```

When the query executes, SQL*Plus asks the user to enter a category ID.

**Example 2 using ACCEPT:**

```sql
ACCEPT p_member NUMBER PROMPT 'Enter Member ID: '

SELECT issue_id, book_id, issue_date
FROM BOOK_ISSUE
WHERE member_id = &p_member;
```

**Explanation:**

- ACCEPT creates a named SQL*Plus substitution variable.
- The PROMPT message asks the user to enter a member ID.
- The entered value is substituted into the SELECT statement.

Substitution variables perform text replacement before the SQL statement is executed. They are different from bind variables.

### 9. Transaction Control Commands

Transaction control commands are used to manage changes made to database records.

The important commands are:

- **COMMIT:** Permanently saves the changes made during a transaction.
- **ROLLBACK:** Cancels changes that have not been committed.
- **SAVEPOINT:** Creates a point within a transaction to which changes can be rolled back.

**Example:**

```sql
UPDATE BOOK
SET available_copies = available_copies - 1
WHERE book_id = 102;

SAVEPOINT book_updated;

SELECT book_id, title, available_copies
FROM BOOK
WHERE book_id = 102;

COMMIT;
```

**Explanation:**

1. The UPDATE command reduces the available copy count by one.
2. SAVEPOINT creates a point in the transaction.
3. SELECT displays the updated book information.
4. COMMIT saves the transaction permanently.

**Example using ROLLBACK:**

```sql
UPDATE BOOK
SET available_copies = 10
WHERE book_id = 102;

ROLLBACK;
```

The uncommitted update is cancelled, restoring the previous value.

