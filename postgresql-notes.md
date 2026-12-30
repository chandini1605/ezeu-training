# PostgreSQL — Learning and Practical Notes

## 1. Introduction to PostgreSQL

PostgreSQL is an open-source relational database management system (RDBMS) used to store, retrieve, manage, and protect application data.

SQL (Structured Query Language) is used to communicate with relational databases.

### Role in Application Development

- Frontend: Collects user input and displays information.
- Backend: Validates requests, implements business logic, and communicates with the database.
- PostgreSQL: Stores and retrieves application data.

Application request flow:

```text
Frontend -> Backend API -> PostgreSQL
Frontend <- Backend API <- PostgreSQL
```

## 2. PostgreSQL Setup and Tools

PostgreSQL was installed locally for practical training.

Tools used:

- psql: Command-line interface for PostgreSQL.
- pgAdmin: Graphical interface for managing PostgreSQL databases.
- VS Code: Writing Python database integration programs.

### Basic Commands

```sql
SELECT VERSION();
SELECT NOW();
```

### Create a Practice Database

```sql
CREATE DATABASE pg_practice;
```

Connect to the database:

```sql
\c pg_practice
```

### Useful psql Commands

| Command | Purpose |
|---|---|
| `\l` | List databases |
| `\c database_name` | Connect to a database |
| `\dt` | List tables |
| `\d table_name` | Describe a table |
| `\conninfo` | Display connection information |
| `\e` | Open the query editor |
| `\r` | Clear the current query buffer |
| `\?` | Display psql command help |
| `\q` | Exit psql |

## 3. Tables, Rows, Columns and Data Types

A table represents a collection of related records.

- Row: An individual record.
- Column: An attribute of a record.
- Schema: The structure and organization of database objects.

### Common Data Types

| Data Type | Purpose |
|---|---|
| INTEGER | Whole numbers |
| BIGINT | Large whole numbers |
| TEXT | Variable-length text |
| VARCHAR(n) | Text with a maximum length |
| BOOLEAN | True or false values |
| NUMERIC(10,2) | Exact decimal values |
| DATE | Calendar date |
| TIMESTAMP | Date and time |
| TIMESTAMPTZ | Timestamp with time-zone awareness |
| UUID | Universally unique identifier |

### NULL Values

NULL represents missing or unknown information. It is different from zero, false, or an empty string.

```sql
SELECT * FROM tasks
WHERE description IS NULL;
```

```sql
SELECT * FROM tasks
WHERE description IS NOT NULL;
```

## 4. SQL Command Categories

| Category | Purpose | Commands |
|---|---|---|
| DDL | Define database structures | CREATE, ALTER, DROP, TRUNCATE |
| DML | Modify records | INSERT, UPDATE, DELETE |
| DQL | Retrieve records | SELECT |
| TCL | Manage transactions | BEGIN, COMMIT, ROLLBACK |
| DCL | Manage permissions | GRANT, REVOKE |

## 5. Creating Tables

### Users Table

```sql
CREATE TABLE users (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Tasks Table

```sql
CREATE TABLE tasks (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    description TEXT,
    status TEXT DEFAULT 'todo',
    user_id INTEGER REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

The user_id column is nullable, allowing a task to remain unassigned.

## 6. CRUD Operations

CRUD stands for Create, Read, Update, and Delete.

### Create — INSERT

```sql
INSERT INTO users (full_name, email)
VALUES
    ('Ravi Kumar', 'ravi@example.com'),
    ('Priya Sharma', 'priya@example.com'),
    ('Asha Reddy', 'asha@example.com');
```

### Read — SELECT

```sql
SELECT * FROM users;
```

Retrieve specific columns:

```sql
SELECT full_name, email
FROM users;
```

### Update — UPDATE

```sql
UPDATE tasks
SET status = 'done'
WHERE id = 1;
```

```sql
UPDATE users
SET is_active = FALSE
WHERE id = 2;
```

### Delete — DELETE

```sql
DELETE FROM tasks
WHERE id = 3;
```

### Safe Update and Delete Practice

Before modifying or deleting records, execute a SELECT statement with the same WHERE condition.

```sql
SELECT * FROM tasks WHERE id = 1;

UPDATE tasks
SET status = 'done'
WHERE id = 1;

SELECT * FROM tasks WHERE id = 1;
```

Without a WHERE condition, UPDATE or DELETE may affect every row in the table.

## 7. Filtering and Sorting

### WHERE

```sql
SELECT * FROM tasks
WHERE status = 'todo';
```

### AND

```sql
SELECT * FROM tasks
WHERE user_id = 1 AND status = 'todo';
```

### OR

```sql
SELECT * FROM tasks
WHERE status = 'todo'
   OR status = 'in_progress';
```

### IN

```sql
SELECT * FROM tasks
WHERE status IN ('todo', 'in_progress');
```

### LIKE and ILIKE

LIKE performs pattern matching. ILIKE performs case-insensitive pattern matching in PostgreSQL.

```sql
SELECT * FROM tasks
WHERE title LIKE '%report%';
```

```sql
SELECT * FROM tasks
WHERE title ILIKE '%report%';
```

### ORDER BY

```sql
SELECT * FROM tasks
ORDER BY created_at DESC, id DESC;
```

ASC sorts in ascending order. DESC sorts in descending order.

### LIMIT

```sql
SELECT * FROM tasks
ORDER BY created_at DESC, id DESC
LIMIT 3;
```

## 8. Primary Keys and Foreign Keys

### Primary Key

A primary key uniquely identifies each record in a table. It does not allow duplicate or NULL values.

```sql
id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

### Foreign Key

A foreign key connects records in related tables and maintains referential integrity.

```sql
user_id INTEGER REFERENCES users(id)
```

### Types of Relationships

- One-to-one: One record is associated with one related record.
- One-to-many: One user can have multiple tasks.
- Many-to-many: Multiple records can be associated with multiple records through a junction table.

## 9. SQL Joins

Joins retrieve related information from multiple tables.

### INNER JOIN

Returns rows that have matching records in both tables.

```sql
SELECT
    t.title,
    t.status,
    u.full_name
FROM tasks t
INNER JOIN users u
    ON t.user_id = u.id;
```

Unassigned tasks are excluded from this result.

### LEFT JOIN

Returns all records from the left table, including records without a matching row in the right table.

```sql
SELECT
    u.full_name,
    t.title
FROM users u
LEFT JOIN tasks t
    ON u.id = t.user_id;
```

Users without tasks appear with NULL values in the task columns.

### Understanding Joined Results

If one user has three tasks, joining the users and tasks tables produces three matching rows for that user.

This is expected behavior in a one-to-many relationship, not duplication of the original user record.

## 10. Aggregate Functions

Aggregate functions summarize multiple records.

| Function | Purpose |
|---|---|
| COUNT() | Count records or non-NULL values |
| SUM() | Calculate a total |
| AVG() | Calculate an average |
| MIN() | Find the minimum value |
| MAX() | Find the maximum value |

### Count Tasks

```sql
SELECT COUNT(*)
FROM tasks;
```

### GROUP BY

Groups records based on common column values.

```sql
SELECT status, COUNT(*) AS task_count
FROM tasks
GROUP BY status;
```

### Count Tasks Assigned to Each User

```sql
SELECT user_id, COUNT(*) AS task_count
FROM tasks
WHERE user_id IS NOT NULL
GROUP BY user_id;
```

### HAVING

Filters grouped results.

```sql
SELECT user_id, COUNT(*) AS task_count
FROM tasks
WHERE user_id IS NOT NULL
GROUP BY user_id
HAVING COUNT(*) > 1;
```

### WHERE vs HAVING

- WHERE filters individual rows before grouping.
- HAVING filters groups after aggregation.

## 11. Database Design and Normalization

Normalization organizes data to reduce unnecessary duplication and improve consistency.

Good database design practices:

- Give each table a clear purpose.
- Use suitable data types.
- Define primary keys and foreign keys.
- Store each fact in the appropriate table.
- Avoid unnecessary duplication.
- Use meaningful table and column names.

For example, user names and email addresses belong in the users table. Tasks should reference the user ID rather than storing the same user information repeatedly.

## 12. Database Constraints

Constraints protect database integrity by preventing invalid records.

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies a record |
| FOREIGN KEY | Maintains valid relationships |
| NOT NULL | Prevents missing values |
| UNIQUE | Prevents duplicate values |
| CHECK | Enforces a condition |
| DEFAULT | Supplies a value when omitted |

DEFAULT supplies a value but is not itself an integrity constraint.

### NOT NULL

```sql
full_name TEXT NOT NULL
```

### UNIQUE

```sql
email TEXT NOT NULL UNIQUE
```

### CHECK

```sql
CREATE TABLE products (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    price NUMERIC(10,2) CHECK (price >= 0)
);
```

Valid record:

```sql
INSERT INTO products (name, price)
VALUES ('Laptop', 45000);
```

Invalid record:

```sql
INSERT INTO products (name, price)
VALUES ('Monitor', -5000);
```

PostgreSQL rejects the negative price because it violates the CHECK constraint.

The price column in this practice table allows NULL. Add NOT NULL if every product must have a price.

### Constraint Testing Results

The following invalid operations were tested and rejected:

- Inserting a user without a required name.
- Inserting a duplicate email address.
- Assigning a task to a nonexistent user.
- Inserting a negative product price.
- Updating a task to an unsupported status.

Application validation provides user-friendly errors, while database constraints provide final protection for stored data.

## 13. Backend Integration with PostgreSQL

A backend communicates with PostgreSQL using a database driver or an ORM.

### Important Concepts

- Database driver: Allows application code to communicate with PostgreSQL.
- Connection: Communication channel between the application and database.
- Connection pool: Reuses existing database connections.
- ORM: Maps database tables and records to application classes and objects.

Technologies used in the Tool Library API:

- FastAPI
- SQLAlchemy
- psycopg
- PostgreSQL

### API Request Workflow

Example endpoint:

```text
GET /users/1/tasks
```

Workflow:

1. The backend receives the HTTP request.
2. The user ID is validated.
3. The backend checks whether the user exists.
4. A parameterized SQL query retrieves the user's tasks.
5. PostgreSQL returns matching records.
6. The backend converts the records into a JSON response.
7. The appropriate HTTP status code is returned.

An existing user without tasks can receive an empty list with HTTP 200. A nonexistent user can receive HTTP 404.

## 14. Parameterized Queries and SQL Injection

SQL injection occurs when untrusted user input is interpreted as part of an SQL command.

### Unsafe Query Construction

```python
# Unsafe: do not use
query = f"SELECT * FROM users WHERE email = '{email}'"
```

User input must not be directly concatenated into SQL statements.

### Safe Parameterized Query

```python
cursor.execute(
    "SELECT * FROM users WHERE email = %s",
    (email,)
)
```

The SQL statement and parameter values are handled separately by the database driver.

### Python Practical Implementation

```python
import psycopg
from getpass import getpass

password = getpass("Enter PostgreSQL password: ")

with psycopg.connect(
    host="localhost",
    port=5432,
    dbname="pg_practice",
    user="postgres",
    password=password
) as conn:

    with conn.cursor() as cursor:

        email = input("Enter email: ")

        query = "SELECT * FROM users WHERE email = %s"

        cursor.execute(query, (email,))

        result = cursor.fetchone()

        if result:
            print("User found:", result)
        else:
            print("User not found")
```

### Testing Results

| Test Case | Result |
|---|---|
| Existing email | User found |
| Nonexistent email | User not found |
| SQL injection-style input | User not found |

Parameterized queries prevented the tested input from changing the intended SQL operation.

### Prepared Statements in PostgreSQL

```sql
PREPARE find_user(TEXT) AS
SELECT * FROM users
WHERE email = $1;
```

```sql
EXECUTE find_user('ravi@example.com');
```

```sql
DEALLOCATE find_user;
```

## 15. Transactions and ACID Properties

A transaction groups related database operations into a single unit of work.

### Transaction Commands

- BEGIN: Starts a transaction.
- COMMIT: Saves transaction changes permanently.
- ROLLBACK: Cancels uncommitted transaction changes.

### Example — Money Transfer

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

This example assumes both accounts exist and the sender has sufficient funds. A real transfer must also validate these conditions and handle concurrent requests.

### ACID Properties

| Property | Explanation |
|---|---|
| Atomicity | All operations succeed together or none are applied |
| Consistency | Defined database integrity rules remain satisfied |
| Isolation | Concurrent transactions are managed according to the isolation level |
| Durability | Committed changes survive failures |

### Rollback Example

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

ROLLBACK;
```

The uncommitted update is cancelled.

### Autocommit

When executing statements outside an explicit transaction in the default psql configuration, each successful statement is automatically committed.

A later ROLLBACK cannot undo an already committed statement.

### Understanding psql Transaction Prompts

| Prompt | Meaning |
|---|---|
| `pg_practice=#` | Normal session |
| `pg_practice=*#` | Active transaction |
| `pg_practice=!#` | Failed transaction |
| `pg_practice-#` | Incomplete SQL statement |

If a transaction fails, execute ROLLBACK before continuing.

### Practical Learning

Transaction commands, autocommit behavior, failed transactions, and rollback behavior were explored during practice.

A successful complete money transfer with before-and-after balance verification remains a useful revision exercise.

## 16. Indexes and Performance

An index is an additional data structure that helps PostgreSQL locate records efficiently.

### Create an Index

```sql
CREATE INDEX tasks_index
ON tasks(user_id);
```

Indexes are useful for columns frequently used in filtering and joins.

### Advantages

- Can improve record retrieval.
- Can improve filtering and join performance.

### Disadvantages

- Require additional storage.
- Add maintenance overhead to INSERT, UPDATE, and DELETE operations.

Indexes should be created according to actual query requirements.

### N+1 Query Problem

The N+1 problem occurs when an application retrieves a collection of records and then executes an additional query for each record.

For example:

- One query retrieves 100 users.
- Another 100 queries retrieve their individual tasks.
- Total: 101 queries.

A suitable join or batched query can reduce unnecessary database round trips.

```sql
SELECT u.full_name, t.title
FROM users u
LEFT JOIN tasks t
    ON u.id = t.user_id;
```

## 17. PostgreSQL Practice Workbook

The PostgreSQL practice workbook was completed using the pg_practice database.

| Exercise | Topic |
|---|---|
| 1 | PostgreSQL version and current timestamp |
| 2 | Create users table |
| 3 | Create tasks table |
| 4 | Insert records and test foreign keys |
| 5 | Retrieve records |
| 6 | Update and delete records |
| 7 | Filtering and sorting |
| 8 | INNER JOIN |
| 9 | LEFT JOIN |
| 10 | Understand one-to-many join results |
| 11 | Aggregation and grouping |
| 12 | Test database constraints |
| 13 | Add and test CHECK constraints |
| 14 | Trace an API feature |
| 15 | Implement parameterized queries |

## 18. Mini Project — Task Manager Database

### Objective

Design a relational database for managing users, projects, and tasks.

### Requirements

- A user can own multiple projects.
- A project can contain multiple tasks.
- Each task has a title, status, and creation timestamp.
- Task status must be todo, in_progress, or done.
- A task may have an assigned user.

### Database Relationships

```text
users
  |
  | One-to-many (project ownership)
  |
projects
  |
  | One-to-many
  |
tasks

users -> tasks (optional task assignment)
```

### Create Projects Table

```sql
CREATE TABLE projects (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    owner_id INTEGER NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Modify Tasks Table

```sql
ALTER TABLE tasks
ADD COLUMN project_id INTEGER REFERENCES projects(id);
```

### Add Status Constraint

```sql
ALTER TABLE tasks
ADD CONSTRAINT tasks_status_check
CHECK (status IN ('todo', 'in_progress', 'done'));
```

```sql
ALTER TABLE tasks
ALTER COLUMN status SET NOT NULL;
```

After assigning existing tasks to valid projects:

```sql
ALTER TABLE tasks
ALTER COLUMN project_id SET NOT NULL;
```

### Insert Projects

```sql
INSERT INTO projects (name, owner_id)
VALUES
    ('Backend Development', 1),
    ('Database Management', 1),
    ('Frontend Development', 3);
```

### Final Practice Dataset

Three users, three projects, and six tasks were available in the completed mini project.

| Task | Status | Project ID |
|---|---|---|
| Prepare report | done | 2 |
| Review code | in_progress | 1 |
| update Documentation | todo | 3 |
| Plan meeting | todo | 1 |
| Create API | done | 1 |
| Design UI | in_progress | 3 |

### Query 1 — Retrieve Tasks for a Project

```sql
SELECT title, status
FROM tasks
WHERE project_id = 1;
```

### Query 2 — Retrieve Tasks with Project and Owner Details

```sql
SELECT
    t.title,
    t.status,
    p.name AS project_name,
    u.full_name AS owner_name
FROM tasks t
INNER JOIN projects p
    ON t.project_id = p.id
INNER JOIN users u
    ON p.owner_id = u.id
ORDER BY t.id;
```

### Query 3 — Count Tasks by Status for Each Project

```sql
SELECT
    p.name AS project_name,
    t.status,
    COUNT(*) AS task_count
FROM tasks t
INNER JOIN projects p
    ON t.project_id = p.id
GROUP BY p.id, p.name, t.status
ORDER BY p.id, t.status;
```

### Query 4 — Update and Verify Task Status

```sql
SELECT id, title, status
FROM tasks
WHERE id = 8;
```

```sql
UPDATE tasks
SET status = 'done'
WHERE id = 8;
```

```sql
SELECT id, title, status
FROM tasks
WHERE id = 8;
```

An attempt to update the status to completed was rejected by the CHECK constraint.

### Proposed Backend API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /projects | Retrieve projects |
| GET | /projects/1/tasks | Retrieve project tasks |
| POST | /projects | Create a project |
| POST | /projects/1/tasks | Create a task |
| PATCH | /tasks/8 | Update task details |
| DELETE | /tasks/8 | Delete a task |
| GET | /projects/1/summary | Retrieve task statistics |

These endpoints were designed conceptually to understand backend integration. They were not implemented as a separate API application.

### Mini Project Outcome

- Designed relational database tables.
- Implemented primary and foreign keys.
- Inserted and managed sample records.
- Retrieved related records using joins.
- Generated grouped summaries.
- Enforced valid task statuses.
- Performed and verified safe updates.
- Understood how a backend API could expose database records.

## 19. Database Migrations

Database migrations provide a version-controlled approach to managing schema changes.

Alembic was integrated into the existing Tool Library API to manage PostgreSQL schema changes using SQLAlchemy models.

The initial migration was generated and tested through upgrade, downgrade, and re-upgrade operations on a separate database.

Detailed implementation and migration commands are documented in `alembic-notes.md`.

