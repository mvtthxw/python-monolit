---
title: Add the admin user and sample rooms
domain: application
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - app/cli.py
  - entrypoint.sh
  - docker-compose.yml
---

# Add the admin user and sample rooms

The `seed` command adds one admin user and three sample rooms. You can run the command more than one time. It does not add a row that exists.

## Before you start

- The database has all migrations. See [Create a database migration](create-migration.md).

## Procedure

1. Set the admin name and password in the `.env` file:

   ```text
   ADMIN_USERNAME=<USERNAME>
   ADMIN_PASSWORD=<PASSWORD>
   ```

   CAUTION: If you do not set `ADMIN_PASSWORD`, the password is `change-me`. This value is public.

2. Run the command:

   ```bash
   flask --app wsgi seed
   ```

   Expected result: the command shows one line for each row and then `Seed complete.`

## Data that the command adds

| Type | Name | Capacity |
| --- | --- | --- |
| Admin user | Value of `ADMIN_USERNAME` | |
| Room | Conference A | 8 |
| Room | Conference B | 12 |
| Room | Conference C | 20 |

## Seed in a container

- The container runs `seed` at start if `SEED_ON_START` is `1` (`entrypoint.sh`).
- Docker Compose sets `SEED_ON_START` to `1` if you do not set it.

## If the procedure fails

- If the admin user exists, the command does not change its password. The application has no command to change a password.

## Related documents

- [Application configuration](../reference/configuration.md)
