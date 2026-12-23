---
title: Create a database migration
domain: application
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - README.md
  - app/models.py
  - migrations/
  - entrypoint.sh
  - ruff.toml
---

# Create a database migration

Create a migration after you change a model. Flask-Migrate (Alembic) creates the migration file from the difference between the models and the database.

## Before you start

- The packages from `requirements-dev.txt` are installed.
- The local database has all existing migrations. Run `flask --app wsgi db upgrade` if you are not sure.

## Procedure

1. Change the model in `app/models.py`.
2. Create the migration file:

   ```bash
   flask --app wsgi db migrate -m "short description"
   ```

   Expected result: a new file in `migrations/versions/`.

3. Read the new file.

   CAUTION: Alembic does not find all changes. For example, it shows a renamed column as a removed column and a new column. A removed column deletes its data.

4. Correct the file if it does not agree with the change that you want.
5. Apply the migration:

   ```bash
   flask --app wsgi db upgrade
   ```

6. Optional: make sure that the downgrade works.

   ```bash
   flask --app wsgi db downgrade
   flask --app wsgi db upgrade
   ```

7. Commit the model change and the migration file together.

## Check the result

1. Run the tests. See [Run the tests](run-tests.md).
2. Make sure that the application starts and that `/ready` returns `{"status":"ok"}`.

## Notes

- The container applies all migrations at each start (`entrypoint.sh`).
- Ruff does not check the `migrations/` directory (`ruff.toml`).

## Related documents

- [Data model](../reference/data-model.md)
