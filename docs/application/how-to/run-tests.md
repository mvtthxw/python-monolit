---
title: Run the tests
domain: application
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - tests/conftest.py
  - tests/test_api.py
  - app/config.py
  - requirements-dev.txt
---

# Run the tests

Run the automatic tests with pytest. The tests do not use the local database.

## Before you start

- The packages from `requirements-dev.txt` are installed. See [Run the application locally](run-locally.md).

## Procedure

1. Go to the root directory of the repository.
2. Run all tests:

   ```bash
   pytest
   ```

   Expected result: pytest shows that all tests passed.

3. Optional: run one test.

   ```bash
   pytest tests/test_api.py::test_health
   ```

## How the tests work

- The fixture `app` in `tests/conftest.py` creates the application with `TestConfig`.
- `TestConfig` uses an in-memory SQLite database. The tests do not change `instance/app.db`.
- `TestConfig` turns off CSRF protection.
- The fixture creates the tables before each test and removes them after each test.
- The fixture `room` adds one active room.

## Tests that exist

| Test | What it checks |
| --- | --- |
| `test_health` | `GET /health` returns 200 and `{"status": "ok"}` |
| `test_ready` | `GET /ready` returns 200 and `{"status": "ok"}` |
| `test_create_reservation` | `POST /api/reservations` returns 201 and a confirmed reservation |
| `test_create_reservation_conflict` | An overlapping reservation for the same room returns 409 |

## Related documents

- [Application overview](../overview.md)
