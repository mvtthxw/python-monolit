---
title: Application overview
domain: application
type: explanation
status: current
last-verified: 2026-12-23
sources:
  - wsgi.py
  - app/__init__.py
  - app/extensions.py
  - app/models.py
  - app/services.py
  - app/decorators.py
  - app/forms.py
  - app/blueprints/
  - tests/test_api.py
---

# Application overview

## Purpose

The application is a room reservation system. It is a Flask monolith. One process gives the HTML pages, the JSON API, and the admin panel.

This document is for a developer or a security reviewer. It explains how the application is built and which rules it applies.

## How it works

### Application factory

`wsgi.py` calls the function `create_app()` in `app/__init__.py`. This function loads the `.env` file, reads the configuration, and starts the extensions. Then it registers the CLI commands and the blueprints.

The extensions are in `app/extensions.py`:

- `db`: Flask-SQLAlchemy. It connects the models to the database.
- `migrate`: Flask-Migrate. It applies the schema migrations.
- `login_manager`: Flask-Login. It keeps the user session.
- `csrf`: Flask-WTF `CSRFProtect`. It adds CSRF tokens to the forms.

### Layers

- A blueprint receives the HTTP request and returns the response.
- `app/services.py` holds the reservation rules. The HTML pages and the JSON API use the same service functions.
- `app/models.py` defines the tables.
- `app/forms.py` defines the HTML forms and their validation.
- `app/cli.py` defines the `seed` command.

### Blueprints

| Blueprint | File | URL prefix | Content |
| --- | --- | --- | --- |
| `main` | `app/blueprints/main.py` | none | Home page, reservation form |
| `auth` | `app/blueprints/auth.py` | none | Log in, log out |
| `admin` | `app/blueprints/admin.py` | `/admin` | Admin panel |
| `health` | `app/blueprints/health.py` | none | Health check, readiness check |
| `rooms_api` | `app/blueprints/rooms.py` | `/api` | List of rooms |
| `reservations_api` | `app/blueprints/reservations.py` | `/api` | List and create reservations |

For each endpoint, see [HTTP endpoints](reference/http-endpoints.md).

## Reservation rules

The function `create_reservation()` in `app/services.py` applies these rules in this sequence:

1. The end time must be after the start time.
2. The room must exist.
3. The room must be active.
4. The new reservation must not overlap a confirmed reservation for the same room.

If a rule fails, the service raises an error. The JSON API changes the error into an HTTP status. The HTML form shows a message.

### Overlap rule

Two time windows overlap if each window starts before the other window ends. A window includes its start time. A window does not include its end time.

Example: a reservation from 10:00 to 11:00 and a reservation from 11:00 to 12:00 do not overlap.

A cancelled reservation does not block a new reservation. The service compares all times in UTC. If a time has no time zone, the service uses UTC for it.

### Cancellation

Only an admin can cancel a reservation. The admin panel calls `cancel_reservation()`. This function sets the status to `cancelled`. The application does not delete reservations.

## Authentication and access

- Only a user with `is_admin` set to true can log in (`app/blueprints/auth.py`).
- The application keeps a password as a hash. It uses `generate_password_hash` from Werkzeug (`app/cli.py`).
- The decorator `admin_required` protects each admin route (`app/decorators.py`).
- If a user is not logged in, `admin_required` sends the user to the login page.
- If a logged-in user is not an admin, `admin_required` sends the user to the home page.
- The HTML forms use CSRF tokens.
- The `reservations_api` blueprint has no CSRF protection. `app/__init__.py` calls `csrf.exempt()` for it.
- The JSON API has no authentication.

## Limits and known problems

These are facts about the current code. The security items are in [Known gaps](../security/known-gaps.md).

- Any client can read all reservations with `GET /api/reservations`. The response includes the name and the email of each guest. It also includes cancelled reservations.
- Any client can create a reservation with `POST /api/reservations`.
- The code does not lock rows between the overlap check and the insert. Thus two requests at the same time can create two overlapping reservations.
- The overlap check reads all confirmed reservations of the room. It compares them in Python, not in the database.
- If `SECRET_KEY` is not set, the application uses the default value `dev-only-change-me` (`app/config.py`).
- The `User` model has no email field. The application does not use `ADMIN_EMAIL`.
- The `seed` command does not change the password of an admin user that exists.
- The tests cover the health check, the readiness check, and the JSON API for reservations. The HTML pages and the admin panel have no tests.

## Related documents

- [HTTP endpoints](reference/http-endpoints.md)
- [Data model](reference/data-model.md)
- [Configuration](reference/configuration.md)
- [Run the application locally](how-to/run-locally.md)
