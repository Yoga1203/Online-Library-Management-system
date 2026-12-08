# WEEK 3 – RELATIONAL DATABASE SCHEMA DESIGN

**Project:** Online Library Management System  
**Course Code:** 2526K33B

**Topics:** Tables, Primary Keys, Foreign Keys, Constraints, and Relationships.

This week we move from the requirements gathered in Weeks 1–3 to a concrete relational database schema for the Online Library Management System project.

Working as Database Designers, we identify the tables (relations), decide each table's primary key, connect tables together with foreign keys, and attach constraints that keep the data valid.

This design will be implemented using Oracle SQL DDL in Week 4.

---

# 1. From ER Model to Relational Schema

A relational schema is derived from the conceptual (ER) design using a standard set of mapping rules.

Applying these rules ensures nothing from the ER model is lost when we move to tables.

| ER Construct | Relational Mapping Rule |
|---|---|
| Strong Entity Type | Becomes a table. Its key attribute becomes the table's PRIMARY KEY. |
| Weak Entity Type | Becomes a table whose primary key is the owner's key plus the weak entity's partial key. A FOREIGN KEY references the owner. |
| 1:1 Relationship | Add the primary key of one table as a FOREIGN KEY in the other (commonly on the side with optional/partial participation). |
| 1:N Relationship | Add the primary key of the "1" side as a FOREIGN KEY on the "N" side table. |
| M:N Relationship | Create a new junction (bridge) table whose primary key is the combination of both participating tables' primary keys, each also a FOREIGN KEY. |
| Multi-valued Attribute | Becomes its own table, with a FOREIGN KEY back to the owning entity's table. |

---

# 2. Business Requirements Recap

The system must manage:

- Library members
- User accounts
- Books
- Book categories
- Authors
- Publishers
- Book issue transactions
- Book return transactions
- Fines
- Search and reports
- Administration support

## Important Business Rules

1. A book can have more than one author, and an author can write more than one book. This is a MANY-TO-MANY (M:N) relationship that needs a junction table.

2. A book belongs to exactly one category and is supplied by exactly one publisher. Both are MANY-TO-ONE relationships.

3. Every issue transaction eventually has at most one return, and a return produces a fine only when the book is late.

---

# 3. Identifying Tables, Keys, and Constraints

Applying the mapping rules to the library business requirements gives eleven tables.

For each table, the constraint column shows the primary key, foreign keys, and other constraints identified at the design stage.

Exact Oracle syntax will be implemented in Week 4.

## 3.1 CATEGORY

Lookup table of book categories/genres (e.g. Fiction, Science, Reference).

| Column | Data Type | Constraint |
|---|---|---|
| category_id | NUMBER(6) | PRIMARY KEY |
| category_name | VARCHAR2(50) | NOT NULL, UNIQUE |
| description | VARCHAR2(200) | — |

## 3.2 PUBLISHER

Publishing house details for each book.

| Column | Data Type | Constraint |
|---|---|---|
| publisher_id | NUMBER(6) | PRIMARY KEY |
| publisher_name | VARCHAR2(100) | NOT NULL |
| contact_no | VARCHAR2(15) | — |
| address | VARCHAR2(200) | — |
| email | VARCHAR2(100) | UNIQUE |

## 3.3 AUTHOR

Author details. A book may have several authors, and an author may write several books (M:N).

| Column | Data Type | Constraint |
|---|---|---|
| author_id | NUMBER(6) | PRIMARY KEY |
| author_name | VARCHAR2(100) | NOT NULL |
| biography | VARCHAR2(500) | — |

## 3.4 USER_ROLE

Lookup table of system roles (Admin, Librarian, Member).

| Column | Data Type | Constraint |
|---|---|---|
| role_id | NUMBER(4) | PRIMARY KEY |
| role_name | VARCHAR2(30) | NOT NULL, UNIQUE |

## 3.5 BOOK

Core catalogue table — one row per book title.

References CATEGORY and PUBLISHER (each many-to-one).

| Column | Data Type | Constraint |
|---|---|---|
| book_id | NUMBER(6) | PRIMARY KEY |
| isbn | VARCHAR2(20) | NOT NULL, UNIQUE |
| title | VARCHAR2(150) | NOT NULL |
| category_id | NUMBER(6) | FOREIGN KEY -> CATEGORY(category_id) |
| publisher_id | NUMBER(6) | FOREIGN KEY -> PUBLISHER(publisher_id) |
| price | NUMBER(8,2) | CHECK (price >= 0) |
| total_copies | NUMBER(4) | CHECK (total_copies >= 0), DEFAULT 1 |
| available_copies | NUMBER(4) | CHECK (available_copies >= 0) |

## 3.6 BOOK_AUTHOR

Junction table that resolves the many-to-many relationship between BOOK and AUTHOR.

It uses a composite primary key.

| Column | Data Type | Constraint |
|---|---|---|
| book_id | NUMBER(6) | PK (part 1), FOREIGN KEY -> BOOK(book_id) |
| author_id | NUMBER(6) | PK (part 2), FOREIGN KEY -> AUTHOR(author_id) |

## 3.7 LIB_USER

Login accounts for librarians, admins, and members.

This table drives the User Management module.

| Column | Data Type | Constraint |
|---|---|---|
| user_id | NUMBER(6) | PRIMARY KEY |
| username | VARCHAR2(30) | NOT NULL, UNIQUE |
| password | VARCHAR2(100) | NOT NULL |
| role_id | NUMBER(4) | FOREIGN KEY -> USER_ROLE(role_id) |
| email | VARCHAR2(100) | UNIQUE |
| created_date | DATE | DEFAULT SYSDATE |

## 3.8 MEMBER

Library members (students/faculty) who borrow books.

Each member is optionally linked to a login account.

| Column | Data Type | Constraint |
|---|---|---|
| member_id | NUMBER(6) | PRIMARY KEY |
| member_name | VARCHAR2(100) | NOT NULL |
| dob | DATE | — |
| address | VARCHAR2(200) | — |
| phone | VARCHAR2(15) | — |
| email | VARCHAR2(100) | NOT NULL, UNIQUE |
| membership_date | DATE | DEFAULT SYSDATE |
| membership_type | VARCHAR2(20) | CHECK (membership_type IN ('STUDENT','FACULTY')) |
| user_id | NUMBER(6) | FOREIGN KEY -> LIB_USER(user_id) |

## 3.9 BOOK_ISSUE

One row per book-issue transaction.

Links a BOOK to the MEMBER who borrowed it.

| Column | Data Type | Constraint |
|---|---|---|
| issue_id | NUMBER(8) | PRIMARY KEY |
| book_id | NUMBER(6) | NOT NULL, FOREIGN KEY -> BOOK(book_id) |
| member_id | NUMBER(6) | NOT NULL, FOREIGN KEY -> MEMBER(member_id) |
| issue_date | DATE | NOT NULL, DEFAULT SYSDATE |
| due_date | DATE | NOT NULL |
| status | VARCHAR2(15) | CHECK (status IN ('ISSUED','RETURNED')), DEFAULT 'ISSUED' |

## 3.10 BOOK_RETURN

Records the return event for an issued book.

One-to-one with BOOK_ISSUE.

| Column | Data Type | Constraint |
|---|---|---|
| return_id | NUMBER(8) | PRIMARY KEY |
| issue_id | NUMBER(8) | NOT NULL, UNIQUE, FOREIGN KEY -> BOOK_ISSUE(issue_id) |
| return_date | DATE | NOT NULL, DEFAULT SYSDATE |

## 3.11 FINE

Fine charged for a late return.

One-to-one with BOOK_RETURN.

| Column | Data Type | Constraint |
|---|---|---|
| fine_id | NUMBER(8) | PRIMARY KEY |
| return_id | NUMBER(8) | NOT NULL, UNIQUE, FOREIGN KEY -> BOOK_RETURN(return_id) |
| fine_amount | NUMBER(6,2) | CHECK (fine_amount >= 0), DEFAULT 0 |
| payment_status | VARCHAR2(10) | CHECK (payment_status IN ('PAID','UNPAID')), DEFAULT 'UNPAID' |
| payment_date | DATE | — |

---

# 4. Relationship Summary

The following table lists every relationship in the schema, its cardinality, the foreign key that implements it, and the business rule it enforces.

| Parent Table | Child Table | Cardinality | Foreign Key |
|---|---|---|---|
| CATEGORY | BOOK | 1:N | book.category_id -> category.category_id |
| PUBLISHER | BOOK | 1:N | book.publisher_id -> publisher.publisher_id |
| BOOK | BOOK_AUTHOR | 1:N | book_author.book_id -> book.book_id |
| AUTHOR | BOOK_AUTHOR | 1:N | book_author.author_id -> author.author_id |
| USER_ROLE | LIB_USER | 1:N | lib_user.role_id -> user_role.role_id |
| LIB_USER | MEMBER | 1:1 (optional) | member.user_id -> lib_user.user_id |
| MEMBER | BOOK_ISSUE | 1:N | book_issue.member_id -> member.member_id |
| BOOK | BOOK_ISSUE | 1:N | book_issue.book_id -> book.book_id |
| BOOK_ISSUE | BOOK_RETURN | 1:1 | book_return.issue_id -> book_issue.issue_id |
| BOOK_RETURN | FINE | 1:1 (optional) | fine.return_id -> book_return.return_id |

## Relationship Explanation

- A category groups many books; each book belongs to one category.
- A publisher publishes many books; each book has one publisher.
- BOOK_AUTHOR resolves the BOOK M:N AUTHOR relationship.
- A book can have many authors and an author can write many books.
- A role (e.g. Librarian) is assigned to many user accounts.
- A member may optionally have one login account.
- A member can issue many books over time; each issue belongs to one member.
- A book title can be issued many times (to different members/dates); each issue record is for one book.
- Each issue transaction has at most one matching return.
- A return generates a fine only if the book was returned late.

---

# 5. Constraint Types Used in This Design

| Constraint | Purpose | Example from the Library Schema |
|---|---|---|
| PRIMARY KEY | Uniquely identifies every row in a table; cannot be NULL. | book_id in BOOK |
| FOREIGN KEY | Enforces referential integrity between a child and parent table. | book_issue.member_id -> member.member_id |
| UNIQUE | Ensures no two rows share the same value in a column, even though it is not the primary key. | book.isbn |
| NOT NULL | Ensures a column must always hold a value. | member.email |
| CHECK | Restricts a column's values to a valid set or range. | membership_type IN ('STUDENT','FACULTY') |
| DEFAULT | Supplies an automatic value when none is given. | book_issue.issue_date DEFAULT SYSDATE |
| Composite PRIMARY KEY | Combines two or more columns to form a unique identifier — used for junction tables. | BOOK_AUTHOR (book_id, author_id) |

## Important Viva Questions

**Question 1: Where does the foreign key go in a 1:N relationship?**

Answer: Always on the MANY side.

Example: category_id sits in BOOK, not in CATEGORY.

**Question 2: How is an M:N relationship implemented?**

Answer: By creating a junction table.

Example: BOOK_AUTHOR connects BOOK and AUTHOR.

**Question 3: What is a composite primary key?**

Answer: A primary key formed using two or more columns together to uniquely identify a record.

Example: BOOK_AUTHOR (book_id, author_id).

---

# 6. Before Week 4

Before Week 4, sketch this schema as an ER/relational diagram on paper or in a tool (e.g. draw.io).

Draw an arrow from each foreign key to the primary key it references.

This diagram becomes your reference for writing the CREATE TABLE statements next week.

---

# 7. Summary

This week we translated the ER-level understanding of the Online Library Management System into a concrete relational schema.

The design contains:

- Eleven tables.
- Each table has a defined primary key.
- Foreign keys implement every 1:1, 1:N, and M:N relationship identified in the requirements.
- Constraints such as UNIQUE, NOT NULL, CHECK, and DEFAULT encode the business rules directly into the database structure.

This schema is the blueprint that will now be implemented in Oracle using SQL DDL statements.
