---
title: Container image
domain: cicd
type: reference
status: current
last-verified: 2026-12-23
sources:
  - Dockerfile
  - .dockerignore
  - entrypoint.sh
---

# Container image

This document describes the application image that `Dockerfile` builds. The image runs the application with Gunicorn.

## Stages

The `Dockerfile` has two stages. Both stages use the same base image.

| Item | Value |
| --- | --- |
| Base image | `python:3.13-alpine`, pinned by `sha256` digest |
| Stage `build` | Creates a virtual environment in `/opt/venv`. Installs `requirements-prod.txt`. Removes pip and `__pycache__` from the virtual environment |
| Final stage | Copies `/opt/venv` from the `build` stage. Copies the application files |

## Final image

| Item | Value |
| --- | --- |
| Work directory | `/app` |
| User | `app`, UID 1010, GID 1010. No password, no home directory, shell `/sbin/nologin` |
| Files | `wsgi.py`, `entrypoint.sh`, `migrations/`, `app/` |
| File owner | `app:app` |
| `entrypoint.sh` mode | `555` (read and execute, no write) |
| Port | 8000 |
| `ENTRYPOINT` | `/app/entrypoint.sh` |
| `CMD` | `gunicorn -b 0.0.0.0:8000 wsgi:app` |

Environment variables in the image:

| Variable | Value | Effect |
| --- | --- | --- |
| `PYTHONDONTWRITEBYTECODE` | `1` | Python does not write `.pyc` files |
| `PYTHONUNBUFFERED` | `1` | Python writes the logs immediately |
| `PATH` | Starts with `/opt/venv/bin` | The virtual environment is the default Python |

## Start sequence

1. `entrypoint.sh` applies the migrations with `flask --app wsgi db upgrade`.
2. If `SEED_ON_START` is `1`, `entrypoint.sh` runs `flask --app wsgi seed`.
3. `entrypoint.sh` starts the `CMD` with `exec`.

For the variables, see [Application configuration](../../application/reference/configuration.md).

## Files that the build does not use

`.dockerignore` removes these items from the build context:

- Version control and CI: `.git`, `.github`
- Development: `.devcontainer`, `.venv`, `.local-venv`, `.cursor`, `.pre-commit-config.yaml`, `ruff.toml`
- Caches: `__pycache__`, `*.py[cod]`, `.pytest_cache`, `.ruff_cache`, `.mypy_cache`, `.coverage`, `htmlcov`
- Local data and secrets: `instance`, `.env`, `*.db`
- Tests and documents: `tests`, `*.md`
- Terraform: `**/.terraform`, `*.tfstate*`

## Limits

- The image has no `HEALTHCHECK`. Docker Compose defines its own health check.
- The `app` user owns the application files. Thus the process can change its own code. Only `entrypoint.sh` has no write permission.
- The final stage removes pip only from `/opt/venv`. The base image keeps its own pip.
- The `CMD` does not set the number of Gunicorn workers. Gunicorn uses its default.

## Related documents

- [Workflows](workflows.md)
- [CI/CD overview](../overview.md)
