# WEEK 4 – CREATING THE DATABASE WITH SQL DDL

**Project:** Online Library Management System  
**Course Code:** 2526K33B

**Topics:** Data Types, PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, and NOT NULL Constraints.

Having completed the database schema design in Week 3, we now implement the design in Oracle using Data Definition Language (DDL).

DDL statements are used to create, modify, and delete database structures.

In this week, we will:

- Create all the tables required for the Online Library Management System.
- Apply PRIMARY KEY and FOREIGN KEY constraints.
- Use UNIQUE, CHECK, and NOT NULL constraints.
- Learn how to modify existing tables using ALTER TABLE.
- Understand DROP TABLE and TRUNCATE TABLE.

---

## 1. DATA DEFINITION LANGUAGE (DDL) – OVERVIEW

Data Definition Language (DDL) is a category of SQL commands used to define and manage the structure of database objects.

| Command | Purpose |
|---|---|
| CREATE TABLE | Creates a new table with columns, data types, and constraints. |
| ALTER TABLE | Modifies the structure of an existing table by adding, modifying, or dropping columns and constraints. |
| DROP TABLE | Permanently removes a table and its data from the database. |
| TRUNCATE TABLE | Removes all records from a table while keeping its structure. |
| RENAME | Changes the name of an existing table or database object. |

### Important Note

DDL statements are automatically committed in Oracle. Once a CREATE, ALTER, or DROP statement executes successfully, the change becomes permanent and cannot be undone using ROLLBACK.

---

## 2. ORACLE DATA TYPES USED IN THIS SCHEMA

Data types specify what kind of information can be stored in a database column.

| Data Type | Description | Usage |
|---|---|---|
| VARCHAR2(n) | Stores variable-length character strings up to n characters. | Names, addresses, emails, ISBNs |
| NUMBER(p) | Stores integer numbers with up to p digits. | book_id, member_id |
| NUMBER(p,s) | Stores numbers with p total digits and s digits after the decimal point. | Price, fine_amount |
| DATE | Stores calendar date and time information. | issue_date, due_date, dob |

### Examples

- `VARCHAR2(50)`: Stores a name with a maximum length of 50 characters.
- `NUMBER(6)`: Stores a number with up to 6 digits.
- `NUMBER(8,2)`: Stores a number with 8 total digits, including 2 decimal places.
- `DATE`: Stores date and time information.

**SYSDATE:** An Oracle function that returns the current system date and time.

---

## 3. TABLE CREATION ORDER

In Oracle, a FOREIGN KEY cannot reference a table that has not yet been created. Therefore, tables must be created in the correct order.

We should create the parent tables first, followed by the child tables that reference them.

### Recommended Creation Order

1. **CATEGORY, PUBLISHER, AUTHOR, USER_ROLE**
   - These tables do not contain foreign keys.
   - They must be created first.

2. **BOOK**
   - References CATEGORY and PUBLISHER.

3. **BOOK_AUTHOR**
   - References BOOK and AUTHOR.

4. **LIB_USER**
   - References USER_ROLE.

5. **MEMBER**
   - References LIB_USER.

6. **BOOK_ISSUE**
   - References BOOK and MEMBER.

7. **BOOK_RETURN**
   - References BOOK_ISSUE.

8. **FINE**
   - References BOOK_RETURN.

This order avoids foreign key dependency errors during table creation.

---

## 4. CREATE TABLE SCRIPTS

CREATE TABLE is a DDL command used to create a new table in a database.

### General Syntax

```sql
CREATE TABLE table_name (
    column1 datatype constraint,
    column2 datatype constraint,
    column3 datatype constraint
);
```

### 4.1 LOOKUP TABLES

Lookup tables store predefined information that can be referenced by other tables. The following tables do not contain foreign keys.

#### A. CATEGORY TABLE

Stores different categories of books, such as Fiction, Science, and Reference.

```sql
CREATE TABLE category (
    category_id NUMBER(6) PRIMARY KEY,
    category_name VARCHAR2(50) NOT NULL UNIQUE,
    description VARCHAR2(200)
);
```

#### B. PUBLISHER TABLE

Stores information about book publishers.

```sql
CREATE TABLE publisher (
    publisher_id NUMBER(6) PRIMARY KEY,
    publisher_name VARCHAR2(100) NOT NULL,
    contact_no VARCHAR2(15),
    address VARCHAR2(200),
    email VARCHAR2(100) UNIQUE
);
```

#### C. AUTHOR TABLE

Stores information about book authors.

```sql
CREATE TABLE author (
    author_id NUMBER(6) PRIMARY KEY,
    author_name VARCHAR2(100) NOT NULL,
    biography VARCHAR2(500)
);
```

#### D. USER_ROLE TABLE

Stores the different roles available in the system, such as Admin, Librarian, and Member.

```sql
CREATE TABLE user_role (
    role_id NUMBER(4) PRIMARY KEY,
    role_name VARCHAR2(30) NOT NULL UNIQUE
);
```

### 4.2 BOOK AND BOOK_AUTHOR TABLES

#### A. BOOK TABLE

Stores the main information about books available in the library. It references CATEGORY and PUBLISHER using foreign keys.

```sql
CREATE TABLE book (
    book_id NUMBER(6) PRIMARY KEY,
    isbn VARCHAR2(20) NOT NULL UNIQUE,
    title VARCHAR2(150) NOT NULL,
    category_id NUMBER(6),
    publisher_id NUMBER(6),
    price NUMBER(8,2) CHECK (price >= 0),
    total_copies NUMBER(4) DEFAULT 1 CHECK (total_copies >= 0),
    available_copies NUMBER(4) CHECK (available_copies >= 0),

    CONSTRAINT fk_book_category
    FOREIGN KEY (category_id)
    REFERENCES category(category_id),

    CONSTRAINT fk_book_publisher
    FOREIGN KEY (publisher_id)
    REFERENCES publisher(publisher_id)
);
```

#### B. BOOK_AUTHOR TABLE

This table connects BOOK and AUTHOR. It resolves the many-to-many relationship between books and authors. A book can have multiple authors, and an author can write multiple books.

```sql
CREATE TABLE book_author (
    book_id NUMBER(6),
    author_id NUMBER(6),

    CONSTRAINT pk_book_author
    PRIMARY KEY (book_id, author_id),

    CONSTRAINT fk_ba_book
    FOREIGN KEY (book_id)
    REFERENCES book(book_id),

    CONSTRAINT fk_ba_author
    FOREIGN KEY (author_id)
    REFERENCES author(author_id)
);
```

**Important:** This table uses a composite primary key consisting of `book_id` and `author_id`.

### 4.3 LIB_USER AND MEMBER TABLES

#### A. LIB_USER TABLE

Stores login account information for administrators, librarians, and members.

```sql
CREATE TABLE lib_user (
    user_id NUMBER(6) PRIMARY KEY,
    username VARCHAR2(30) NOT NULL UNIQUE,
    password VARCHAR2(100) NOT NULL,
    role_id NUMBER(4),
    email VARCHAR2(100) UNIQUE,
    created_date DATE DEFAULT SYSDATE,

    CONSTRAINT fk_user_role
    FOREIGN KEY (role_id)
    REFERENCES user_role(role_id)
);
```

#### B. MEMBER TABLE

Stores information about library members, including students and faculty members.

```sql
CREATE TABLE member (
    member_id NUMBER(6) PRIMARY KEY,
    member_name VARCHAR2(100) NOT NULL,
    dob DATE,
    address VARCHAR2(200),
    phone VARCHAR2(15),
    email VARCHAR2(100) NOT NULL UNIQUE,
    membership_date DATE DEFAULT SYSDATE,

    membership_type VARCHAR2(20)
    CHECK (membership_type IN ('STUDENT', 'FACULTY')),

    user_id NUMBER(6),

    CONSTRAINT fk_member_user
    FOREIGN KEY (user_id)
    REFERENCES lib_user(user_id)
);
```

### 4.4 BOOK_ISSUE, BOOK_RETURN, AND FINE TABLES

#### A. BOOK_ISSUE TABLE

Stores information about books issued to library members.

```sql
CREATE TABLE book_issue (
    issue_id NUMBER(8) PRIMARY KEY,
    book_id NUMBER(6) NOT NULL,
    member_id NUMBER(6) NOT NULL,
    issue_date DATE DEFAULT SYSDATE NOT NULL,
    due_date DATE NOT NULL,

    status VARCHAR2(15) DEFAULT 'ISSUED'
    CHECK (status IN ('ISSUED', 'RETURNED')),

    CONSTRAINT fk_issue_book
    FOREIGN KEY (book_id)
    REFERENCES book(book_id),

    CONSTRAINT fk_issue_member
    FOREIGN KEY (member_id)
    REFERENCES member(member_id)
);
```

#### B. BOOK_RETURN TABLE

Stores information about returned books.

```sql
CREATE TABLE book_return (
    return_id NUMBER(8) PRIMARY KEY,
    issue_id NUMBER(8) NOT NULL UNIQUE,
    return_date DATE DEFAULT SYSDATE NOT NULL,

    CONSTRAINT fk_return_issue
    FOREIGN KEY (issue_id)
    REFERENCES book_issue(issue_id)
);
```

#### C. FINE TABLE

Stores fine information for books returned after their due dates.

```sql
CREATE TABLE fine (
    fine_id NUMBER(8) PRIMARY KEY,
    return_id NUMBER(8) NOT NULL UNIQUE,
    fine_amount NUMBER(6,2) DEFAULT 0
    CHECK (fine_amount >= 0),

    payment_status VARCHAR2(10) DEFAULT 'UNPAID'
    CHECK (payment_status IN ('PAID', 'UNPAID')),

    payment_date DATE,

    CONSTRAINT fk_fine_return
    FOREIGN KEY (return_id)
    REFERENCES book_return(return_id)
);
```

---

## 5. MODIFYING TABLES WITH ALTER TABLE

ALTER TABLE is a DDL command used to modify the structure of an existing table.

It allows us to:

- Add a new column.
- Modify an existing column.
- Add a constraint.
- Drop a constraint.

### 5.1 Adding a New Column

The ADD operation is used to add a new column to an existing table.

```sql
ALTER TABLE member
ADD (mobile_alt VARCHAR2(15));
```

**Explanation:** This command adds a new column named `mobile_alt` to the MEMBER table.

### 5.2 Modifying an Existing Column

The MODIFY operation is used to change the properties of an existing column.

```sql
ALTER TABLE book
MODIFY (title VARCHAR2(200));
```

**Explanation:** This command increases the maximum size of the title column from 150 to 200 characters.

### 5.3 Adding a Constraint

We can add a constraint even after creating a table.

```sql
ALTER TABLE fine
ADD CONSTRAINT chk_fine_amount
CHECK (fine_amount >= 0);
```

**Explanation:** This command ensures that the fine amount cannot be negative.

### 5.4 Dropping a Constraint

The DROP CONSTRAINT operation removes an existing constraint from a table.

```sql
ALTER TABLE member
DROP CONSTRAINT fk_member_user;
```

**Explanation:** This removes the foreign key constraint named `fk_member_user` from the MEMBER table.

### 5.5 Renaming a Table

The RENAME command changes the name of an existing table.

```sql
RENAME lib_user TO app_user;
```

**Explanation:** This changes the table name from LIB_USER to APP_USER.

---

## 6. DROP TABLE AND TRUNCATE TABLE

DROP TABLE and TRUNCATE TABLE are DDL commands, but they perform different operations.

### 6.1 TRUNCATE TABLE

TRUNCATE removes all records from a table but keeps the table structure.

```sql
TRUNCATE TABLE book_issue;
```

**Explanation:**

- Deletes all rows from BOOK_ISSUE.
- Keeps the table structure.
- Removes all existing records quickly.
- Cannot be undone using ROLLBACK in Oracle.

### 6.2 DROP TABLE

DROP TABLE permanently removes the table along with its data and structure.

```sql
DROP TABLE fine;
```

**Explanation:**

- Removes all records.
- Deletes the table structure.
- The table no longer exists in the database.
- Cannot be undone using ROLLBACK in Oracle.

### 6.3 Dropping a Parent Table with Foreign Key References

A parent table cannot normally be dropped while another table references it through a foreign key.

We can use CASCADE CONSTRAINTS when necessary.

```sql
DROP TABLE book_return CASCADE CONSTRAINTS;
```

**Explanation:** This drops BOOK_RETURN and removes the referential constraints that reference it.

---

## 7. DIFFERENCE BETWEEN DELETE, TRUNCATE, AND DROP

This is an important examination question.

| Feature | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| SQL Category | DML | DDL | DDL |
| Purpose | Removes selected or all rows | Removes all rows | Removes the entire table |
| WHERE Clause | Supported | Not supported | Not supported |
| Table Structure | Retained | Retained | Removed |
| ROLLBACK | Possible before commit | Not possible in Oracle | Not possible in Oracle |
| Speed | Generally slower for large deletions | Generally faster | Removes the object itself |

### DELETE Example

```sql
DELETE FROM member
WHERE member_id = 101;
```

Removes only the member whose ID is 101.

### TRUNCATE Example

```sql
TRUNCATE TABLE member;
```

Removes all records from the MEMBER table while keeping its structure.

### DROP Example

```sql
DROP TABLE member;
```

Completely removes the MEMBER table.

---


