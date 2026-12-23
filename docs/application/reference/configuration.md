---
title: Application configuration
domain: application
type: reference
status: current
last-verified: 2026-12-23
sources:
  - app/__init__.py
  - app/config.py
  - app/cli.py
  - entrypoint.sh
  - .env.example
  - docker-compose.yml
  - .gitignore
---

# Application configuration

The application reads its configuration from environment variables. `create_app()` loads the `.env` file first (`load_dotenv()` in `app/__init__.py`).

CAUTION: Do not commit the `.env` file. The file `.gitignore` contains `.env`.

## Environment variables

| Variable | Used by | Default in code | Value in `.env.example` | Meaning |
| --- | --- | --- | --- | --- |
| `SECRET_KEY` | `app/config.py` | `dev-only-change-me` | `dev-only-change-me` | Key that signs the session and the CSRF tokens |
| `DATABASE_URL` | `app/config.py` | `sqlite:///app.db` | `sqlite:///app.db` | SQLAlchemy database URL |
| `ADMIN_USERNAME` | `app/cli.py` (`seed`) | `admin` | `admin` | Name of the admin user that `seed` creates |
| `ADMIN_PASSWORD` | `app/cli.py` (`seed`) | `change-me` | `change-me` | Password of the admin user that `seed` creates |
| `ADMIN_EMAIL` | none | | `admin@example.com` | Not used. The `User` model has no email field |
| `SEED_ON_START` | `entrypoint.sh` | `0` | not in the file | If `1`, the container runs `seed` at start |

CAUTION: Change `SECRET_KEY` and `ADMIN_PASSWORD` in each environment that is not local. The defaults are public in the repository.

## Database location

- With `sqlite:///app.db`, Flask-SQLAlchemy puts the file in the `instance/` directory. The file `.gitignore` contains `instance/`.
- Docker Compose uses PostgreSQL. It sets `DATABASE_URL` to `postgresql+psycopg://monolit:monolit@db:5432/monolit` (`docker-compose.yml`).

## Values in Docker Compose

`docker-compose.yml` sets these values for the `web` service. You can override each value with a variable of the same name.

| Variable | Value |
| --- | --- |
| `SECRET_KEY` | `${SECRET_KEY:-dev-only-change-me}` |
| `DATABASE_URL` | Fixed PostgreSQL URL. No override |
| `SEED_ON_START` | `${SEED_ON_START:-1}` |
| `ADMIN_USERNAME` | `${ADMIN_USERNAME:-admin}` |
| `ADMIN_PASSWORD` | `${ADMIN_PASSWORD:-change-me}` |
| `ADMIN_EMAIL` | `${ADMIN_EMAIL:-admin@example.com}` |

## Configuration classes

| Class | Use | Settings |
| --- | --- | --- |
| `Config` | Default | `SECRET_KEY`, `SQLALCHEMY_DATABASE_URI` from the environment. `SQLALCHEMY_TRACK_MODIFICATIONS = False` |
| `TestConfig` | Tests | `TESTING = True`. Fixed test key. In-memory SQLite with `StaticPool`. `WTF_CSRF_ENABLED = False` |

## Container start

`entrypoint.sh` runs these commands before the main command:

1. `flask --app wsgi db upgrade`. This command always runs.
2. `flask --app wsgi seed`. This command runs only if `SEED_ON_START` is `1`.

## Related documents

- [Application overview](../overview.md)
- [Run the application locally](../how-to/run-locally.md)
- [Add the admin user and sample rooms](../how-to/seed-data.md)
