---
title: Run the application locally
domain: application
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - README.md
  - .env.example
  - docker-compose.yml
  - entrypoint.sh
  - .devcontainer/devcontainer.json
---

# Run the application locally

Use one of two procedures. The Flask development server uses SQLite. Docker Compose uses PostgreSQL and Gunicorn.

## Run with the Flask development server

### Before you start

- Python. For the version, see [Tool versions](../../dev-environment/reference/tool-versions.md).
- A clone of the repository.
- If you use the devcontainer, the devcontainer creates `.venv` and installs the packages. Start at step 4.

### Procedure

1. Go to the root directory of the repository.
2. Create a virtual environment and activate it:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install the packages:

   ```bash
   pip install -r requirements-dev.txt
   ```

4. Copy the example configuration:

   ```bash
   cp .env.example .env
   ```

   CAUTION: Do not commit the `.env` file.

5. Apply the database migrations:

   ```bash
   flask --app wsgi db upgrade
   ```

6. Add the admin user and the sample rooms:

   ```bash
   flask --app wsgi seed
   ```

7. Start the server:

   CAUTION: This command turns on the debugger and listens on all network interfaces. Use it only on a network that you trust.

   ```bash
   flask --app wsgi run --debug --host 0.0.0.0 --port 5000
   ```

   Expected result: the application is available at `http://localhost:5000`.

### Check the result

1. Send a request to the health check:

   ```bash
   curl -s http://localhost:5000/health
   ```

2. Make sure that the response is `{"status":"ok"}`.
3. Send a request to the readiness check:

   ```bash
   curl -s http://localhost:5000/ready
   ```

4. Make sure that the response is `{"status":"ok"}`.

## Run with Docker Compose

### Before you start

- Docker with the `docker-compose` command.

### Procedure

1. Go to the root directory of the repository.
2. Optional: set `SECRET_KEY` and `ADMIN_PASSWORD` in the `.env` file. If you do not set them, Compose uses public default values.
3. Build and start the services:

   ```bash
   docker-compose up --build -d
   ```

   Expected result: Compose starts `db` (PostgreSQL) and `web` (Gunicorn). The `web` container applies the migrations and runs `seed`.

### Check the result

1. Send a request to `http://localhost:8000/ready`.
2. Make sure that the response is `{"status":"ok"}`.

### Stop the services

1. Stop the services:

   ```bash
   docker-compose down
   ```

2. Optional: remove the database volume.

   CAUTION: This command deletes all data in the local database.

   ```bash
   docker-compose down -v
   ```

## If the procedure fails

- If `/ready` returns 503, make sure that the database is available and that you applied the migrations.
- If port 5000 or port 8000 is in use, stop the other process or use a different port.

## Related documents

- [Application configuration](../reference/configuration.md)
- [Add the admin user and sample rooms](seed-data.md)
- [Run the tests](run-tests.md)
