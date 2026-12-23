---
title: Data model
domain: application
type: reference
status: current
last-verified: 2026-12-23
sources:
  - app/models.py
  - app/forms.py
  - migrations/versions/18d5f755af6b_initial_users_rooms_reservations.py
---

# Data model

The models are in `app/models.py`. The models are the source of the schema. The migrations in `migrations/versions/` apply the schema to the database.

## Tables

```mermaid
erDiagram
    rooms ||--o{ reservations : has
    users {
        int id PK
        string username UK
        string password_hash
        bool is_admin
    }
    rooms {
        int id PK
        string name UK
        int capacity
        text description
        bool is_active
    }
    reservations {
        int id PK
        int room_id FK
        string guest_name
        string guest_email
        datetime starts_at
        datetime ends_at
        string status
        datetime created_at
    }
```

The diagram shows three tables. A room has zero or more reservations. The `users` table has no relation to the other tables.

### users

| Column | Type | Null | Default | Note |
| --- | --- | --- | --- | --- |
| `id` | integer | no | | Primary key |
| `username` | string | no | | Unique |
| `password_hash` | string | no | | Werkzeug hash |
| `is_admin` | boolean | no | `False` | Only admin users can log in |

### rooms

| Column | Type | Null | Default | Note |
| --- | --- | --- | --- | --- |
| `id` | integer | no | | Primary key |
| `name` | string | no | | Unique |
| `capacity` | integer | no | | The admin form accepts 1 to 1000 |
| `description` | text | yes | | The admin form accepts a maximum of 2000 characters |
| `is_active` | boolean | no | `True` | An inactive room does not accept reservations |

### reservations

| Column | Type | Null | Default | Note |
| --- | --- | --- | --- | --- |
| `id` | integer | no | | Primary key |
| `room_id` | integer | no | | Foreign key to `rooms.id` |
| `guest_name` | string | no | | The HTML form accepts a maximum of 120 characters |
| `guest_email` | string | no | | The HTML form accepts a maximum of 255 characters |
| `starts_at` | datetime | no | | No time zone in the column |
| `ends_at` | datetime | no | | No time zone in the column |
| `status` | string | no | `confirmed` | `confirmed` or `cancelled` |
| `created_at` | datetime | no | Current UTC time | Set by the application, not by the database |

## Limits of the schema

- The string columns have no length limit in the database. Only the HTML forms limit the length.
- The database does not prevent overlapping reservations. Only the service checks for overlaps.
- The datetime columns do not keep a time zone. The service compares times as UTC.

## Migrations

| Revision | File | Content |
| --- | --- | --- |
| `18d5f755af6b` | `migrations/versions/18d5f755af6b_initial_users_rooms_reservations.py` | Creates the three tables |

To add a migration, see [Create a database migration](../how-to/create-migration.md).

## Related documents

- [Application overview](../overview.md)
- [HTTP endpoints](http-endpoints.md)
