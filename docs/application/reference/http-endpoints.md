---
title: HTTP endpoints
domain: application
type: reference
status: current
last-verified: 2026-12-23
sources:
  - app/__init__.py
  - app/blueprints/main.py
  - app/blueprints/auth.py
  - app/blueprints/admin.py
  - app/blueprints/health.py
  - app/blueprints/rooms.py
  - app/blueprints/reservations.py
  - app/decorators.py
---

# HTTP endpoints

This document lists all HTTP endpoints of the application.

Access values:

- **Public**: no login.
- **Admin**: the route uses `admin_required`.

CSRF values:

- **Yes**: the form must send a valid CSRF token.
- **Exempt**: the blueprint has no CSRF protection.
- **n/a**: the method is `GET`.

## HTML pages

| Method | Path | Blueprint | Access | CSRF | Content |
| --- | --- | --- | --- | --- | --- |
| GET | `/` | `main` | Public | n/a | Active rooms and confirmed reservations |
| GET, POST | `/book` | `main` | Public | Yes | Reservation form |
| GET, POST | `/login` | `auth` | Public | Yes | Login form. Only admin users can log in |
| POST | `/logout` | `auth` | Public | Yes | Ends the session |
| GET | `/admin/` | `admin` | Admin | n/a | All rooms and all reservations |
| GET, POST | `/admin/rooms/new` | `admin` | Admin | Yes | Create a room |
| GET, POST | `/admin/rooms/<room_id>/edit` | `admin` | Admin | Yes | Edit a room. Returns 404 if the room does not exist |
| POST | `/admin/reservations/<reservation_id>/cancel` | `admin` | Admin | Yes | Cancel a reservation. Returns 404 if the reservation does not exist |

## Health checks

| Method | Path | Response | Meaning |
| --- | --- | --- | --- |
| GET | `/health` | 200, `{"status": "ok"}` | The process runs. The check does not use the database |
| GET | `/ready` | 200, `{"status": "ok"}` | The database answers `SELECT 1` |
| GET | `/ready` | 503, `{"status": "unavailable"}` | The database does not answer. The response does not show the error |

## JSON API

All API endpoints are public. The `reservations_api` blueprint is CSRF exempt.

### GET /api/rooms

Returns a list of active rooms, in name order.

| Field | Type |
| --- | --- |
| `id` | integer |
| `name` | string |
| `capacity` | integer |
| `description` | string or null |

### GET /api/reservations

Returns all reservations, in start time order. The list includes cancelled reservations.

| Field | Type |
| --- | --- |
| `id` | integer |
| `room_id` | integer |
| `guest_name` | string |
| `guest_email` | string |
| `starts_at` | ISO 8601 string |
| `ends_at` | ISO 8601 string |
| `status` | `confirmed` or `cancelled` |
| `created_at` | ISO 8601 string |

### POST /api/reservations

Creates a confirmed reservation. The body must be JSON.

| Field | Type | Rule |
| --- | --- | --- |
| `room_id` | integer | Required |
| `guest_name` | string | Required. Must not be empty after the API removes spaces |
| `guest_email` | string | Required. Must not be empty after the API removes spaces. The API does not check the format |
| `starts_at` | ISO 8601 string | Required. The API accepts `Z` as UTC |
| `ends_at` | ISO 8601 string | Required. Must be after `starts_at` |

Example:

```bash
curl -s -X POST http://localhost:5000/api/reservations \
  -H 'Content-Type: application/json' \
  -d '{"room_id":1,"guest_name":"Ada","guest_email":"ada@example.com","starts_at":"2026-08-01T10:00:00+00:00","ends_at":"2026-08-01T11:00:00+00:00"}'
```

Responses:

| Status | Body | Cause |
| --- | --- | --- |
| 201 | The reservation, with the fields of `GET /api/reservations` | The API created the reservation |
| 400 | `{"error": "JSON body required"}` | The body is not a JSON object |
| 400 | `{"error": "missing fields: ..."}` | One or more required fields are not in the body |
| 400 | `{"error": "..."}` | A value has the wrong type, a date is not valid, a name or an email is empty, or the end time is not after the start time |
| 404 | `{"error": "<room_id>"}` | The room does not exist or is not active |
| 409 | `{"error": "reservation conflict"}` | The time window overlaps a confirmed reservation for the same room |

The HTML form at `/book` checks the email format. The JSON API does not check it.

## Related documents

- [Application overview](../overview.md)
- [Data model](data-model.md)
