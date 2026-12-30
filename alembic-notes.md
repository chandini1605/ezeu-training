# Alembic — Learning Notes

## 1. Introduction

Alembic is a database migration tool for SQLAlchemy that manages and versions database schema changes.

It is used to:

- Create and modify database tables.
- Add or remove columns and constraints.
- Track database schema versions.
- Apply and reverse migrations.
- Maintain consistent database structures across environments.

SQLAlchemy defines database models, while Alembic manages changes to the database schema.

## 2. Installation and Initialization

Install Alembic:

```bash
python -m pip install alembic
```

Verify installation:

```bash
python -m alembic --version
```

Initialize Alembic:

```bash
python -m alembic init alembic
```

Installed version: Alembic 1.20.1.

## 3. Alembic File Structure

```text
alembic/
|-- versions/
|-- env.py
|-- README
`-- script.py.mako

alembic.ini
```

- `alembic.ini`: Main configuration file.
- `env.py`: Configures database connectivity and model metadata.
- `versions/`: Stores migration files.
- `script.py.mako`: Template for generating migrations.

## 4. SQLAlchemy Integration

Alembic uses SQLAlchemy metadata to understand the application's database structure.

```python
from tool_library.database import Base, DATABASE_URL
from tool_library import models

target_metadata = Base.metadata
```

Importing the models registers their table definitions.

DATABASE_URL is loaded from the existing environment configuration instead of hardcoding database credentials.

Alembic compares the database schema with model metadata when generating migrations.

## 5. Generate a Migration

```bash
python -m alembic revision --autogenerate -m "Create tools and checkouts tables"
```

Autogenerate identifies differences between the existing database schema and SQLAlchemy models.

The generated migration must be reviewed before applying it.

Generating a migration does not immediately modify the database.

## 6. Upgrade and Downgrade

### Upgrade

Applies database schema changes.

```bash
python -m alembic upgrade head
```

### Downgrade

Reverses database schema changes.

```bash
python -m alembic downgrade -1
```

Reverse all migrations:

```bash
python -m alembic downgrade base
```

Downgrading may delete tables, columns and stored data.

## 7. Migration Revisions

Each migration contains a unique revision ID and a reference to its preceding migration.

```python
revision = 'b57d685187de'
down_revision = None
```

The initial migration has no preceding revision.

Alembic automatically creates the `alembic_version` table to track the applied revision.

```sql
SELECT * FROM alembic_version;
```

Repeated upgrades do not change the revision ID unless a new migration is applied.

## 8. Important Commands

| Command | Purpose |
|---|---|
| alembic init alembic | Initialize Alembic |
| alembic revision --autogenerate -m "message" | Generate migration |
| alembic upgrade head | Apply pending migrations |
| alembic downgrade -1 | Reverse one migration |
| alembic downgrade base | Reverse all migrations |
| alembic current | Check current revision |
| alembic history | View migration history |
| alembic heads | View latest revision heads |
| alembic check | Check for pending schema changes |
| alembic stamp revision_id | Record revision without executing migrations |

Commands can also be executed using `python -m alembic`.

## 9. Practical Implementation — Tool Library API

Alembic was integrated into the existing FastAPI, SQLAlchemy and PostgreSQL application.

Initial migration:

```text
b57d685187de_create_tools_and_checkouts_tables.py
```

The migration creates:

- `tools`: Stores tool details and availability.
- `checkouts`: Stores checkout and return information.
- Foreign key relationship between checkouts.tool_id and tools.id.

During upgrade, the tools table is created before checkouts.

During downgrade, checkouts is removed before tools to maintain the correct dependency order.

## 10. Migration Testing

A separate PostgreSQL database named `tool_library_migration_test` was created to protect existing application data.

The following operations were successfully tested:

- Initial migration generation.
- Upgrade to the latest revision.
- Verification of tables and constraints.
- Verification of migration revision.
- Downgrade to base.
- Reapplication of the migration.

### Database Verification Commands

```sql
SELECT current_database();
```

```sql
\dt
\d tools
\d checkouts
```

```sql
SELECT * FROM alembic_version;
```

### Backend Regression Testing

```bash
python -m pytest -v
```

Result:

```text
29 passed in 3.61s
```

All existing backend tests passed after Alembic integration.

## 11. Existing Database Considerations

Generating an initial migration against a database that already matches the models may produce an empty migration.

Applying an initial migration to a database containing the same tables may cause errors.

The stamp command can establish a migration baseline without executing schema changes, but only after verifying schema compatibility.

The original application database was not migrated or stamped during this assignment.

## 12. Best Practices

- Store database credentials in environment variables.
- Review autogenerated migration files.
- Verify the target database before running migrations.
- Test migrations using a separate database.
- Back up important data before destructive operations.
- Track migration files using Git.
- Run backend tests after schema changes.

