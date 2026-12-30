# Tool Library API

A backend REST API built using Python, FastAPI, SQLAlchemy, and PostgreSQL to manage tools and their checkout and return operations.

## Features

- View all tools.
- Retrieve a tool by its ID.
- Add new tools.
- Update tool details.
- Delete tools.
- Check out tools.
- Return checked-out tools.
- Store data persistently using PostgreSQL.
- Manage database schema changes using Alembic migrations.
- Handle errors and log application activity.
- Test API functionality using pytest.

## Technologies Used

- Python
- FastAPI
- SQLAlchemy
- PostgreSQL
- Alembic
- Pydantic
- Pytest
- Uvicorn

## Project Setup

### 1. Clone the Repository

```bash
git clone https://github.com/chandini1605/ezeu-training.git
cd ezeu-training
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

For Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root.

Add the following configuration:

```env
DATABASE_URL=your_postgresql_database_url
TEST_DATABASE_URL=your_test_database_url
SQLALCHEMY_ECHO=false
```

Replace the placeholder values with your PostgreSQL connection strings.

Create the application and test databases in PostgreSQL before connecting to them.

**Note:** Keep your `.env` file private. Do not upload it to GitHub. Always use a separate database for automated testing.

### 6. Apply Database Migrations

For a newly created, empty PostgreSQL database, execute:

```bash
python -m alembic upgrade head
```

This creates the required database tables and records the applied migration revision.

For an existing database that already contains application tables, verify schema compatibility before establishing an Alembic baseline.

### 7. Run the Application

Start the FastAPI development server:

```bash
python -m uvicorn app:app --reload
```

### 8. Access API Documentation

Open the following URL in your browser:

```text
http://127.0.0.1:8000/docs
```

You can explore and test the API endpoints using Swagger UI.

## Database Migrations

Alembic is used to manage, track, and version database schema changes.

The Alembic configuration uses the existing database connection settings and SQLAlchemy model metadata.

### Initial Migration

The initial migration creates the following tables:

**Tools**

- `id` — Primary key.
- `name` — Tool name.
- `category` — Tool category.
- `available` — Tool availability status.

**Checkouts**

- `id` — Primary key.
- `tool_id` — Foreign key referencing the tools table.
- `borrower_name` — Name of the borrower.
- `borrowed_at` — Checkout timestamp.
- `returned_at` — Return timestamp, which can be NULL.

Alembic also automatically creates the `alembic_version` table to track the currently applied migration revision.

Initial migration revision:

```text
b57d685187de
```

### Apply Migrations

```bash
python -m alembic upgrade head
```

Applies pending migrations to bring the database schema to the latest revision.

### Check the Current Migration

```bash
python -m alembic current
```

Displays the currently applied migration revision.

### View Migration History

```bash
python -m alembic history
```

Displays the available migration history.

### Generate a New Migration

After modifying the SQLAlchemy models, execute:

```bash
python -m alembic revision --autogenerate -m "Describe schema changes"
```

Review the generated migration file before applying it.

Apply the new migration using:

```bash
python -m alembic upgrade head
```

### Roll Back a Migration

To roll back the most recent migration:

```bash
python -m alembic downgrade -1
```

To roll back all migrations:

```bash
python -m alembic downgrade base
```

**Warning:** Downgrading migrations may remove tables, columns, and stored data. Always verify the target database and test downgrade operations on a disposable database.

### Migration Testing

The initial migration was tested using a separate PostgreSQL database named `tool_library_migration_test`.

The following operations were successfully verified:

- Alembic installation and initialization.
- Integration with SQLAlchemy models and database configuration.
- Automatic generation of the initial migration.
- Upgrade to the latest migration revision.
- Creation of the tools and checkouts tables.
- Verification of primary keys and foreign key constraints.
- Verification of column data types and nullability.
- Verification of the default checkout timestamp.
- Migration revision tracking using the alembic_version table.
- Downgrade to the base revision.
- Removal of application tables during downgrade.
- Successful reapplication of the initial migration.

The original application database was not modified during migration testing.

## Run Tests

Ensure that `TEST_DATABASE_URL` points to a separate test database.

Execute the test suite:

```bash
python -m pytest -v
```

The test suite verifies API functionality, database operations, validation, error handling, and checkout and return operations.

## Logging

Application logs are recorded in `app.log`.

The application uses different logging levels:

- DEBUG
- INFO
- WARNING
- ERROR
- CRITICAL

Log files are excluded from Git tracking.

## Project Structure

```text
tool-library-api/
|
|-- alembic/
|   |-- versions/
|   |   `-- b57d685187de_create_tools_and_checkouts_tables.py
|   |-- env.py
|   |-- README
|   `-- script.py.mako
|
|-- tool_library/
|   |-- __init__.py
|   |-- database.py
|   |-- logger_config.py
|   |-- models.py
|   |-- tools_data.py
|   `-- tool_rules.py
|
|-- tests/
|-- frontend/
|
|-- alembic.ini
|-- app.py
|-- main.py
|-- test_logger.py
|-- .env
|-- .gitignore
|-- requirements.txt
|-- README.md
|
|-- automatedtesting.md
|-- configmanagement.md
|-- dbdesign.md
|-- errorhandling_logging.md
|-- APPLICATIONLOG.MD
|-- fastapi-notes.md
|-- pydantic.md
|-- pytest-notes.md
`-- request-flow.md
```

## Purpose

This project demonstrates practical backend development concepts, including REST API development, database integration, ORM usage, database schema migrations, version control, automated testing, configuration management, error handling, and application logging.

It also demonstrates how Alembic can be used to manage database schema changes in a structured, repeatable, and version-controlled manner.