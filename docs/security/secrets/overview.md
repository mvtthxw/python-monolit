---
title: Secrets
domain: security
type: explanation
status: current
last-verified: 2026-12-23
sources:
  - .github/workflows/security.yml
  - .github/workflows/build_image.yml
  - .pre-commit-config.yaml
  - .gitignore
  - .dockerignore
  - .env.example
  - .devcontainer/devcontainer.json
  - app/config.py
  - docker-compose.yml
---

# Secrets

## Purpose

This document describes how the project keeps secrets out of the code, and where the secrets are.

## Secret detection

The project finds secrets at three points:

| Point | Tool | What it scans | Mode |
| --- | --- | --- | --- |
| Before a commit | Gitleaks pre-commit hook | Staged changes | Block |
| On a push to GitHub | GitHub push protection | Pushed commits, for known secret types | Block |
| After a push | Gitleaks in `security.yml` | Commits of the push. Full history on a manual start | Block (job) |
| After a push | GitHub secret scanning | Repository and history | Report |

The GitHub settings are not in the repository files. See [Security overview](../overview.md).

Gitleaks in CI writes its report to the job summary and to an artifact. It does not upload SARIF. GitHub secret scanning had no open alert on 2026-12-23.

## Where the secrets are

| Secret | Location | Who creates it |
| --- | --- | --- |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | GitHub repository secrets | A person, after the Terraform apply |
| `AWS_REGION`, `AWS_ACCOUNT_ID`, `ECR_REPOSITORY` | GitHub repository secrets | A person. These values are not secret, but they are in secrets |
| `SECRET_KEY` | `.env` on the local machine, or the container environment | A person |
| `ADMIN_PASSWORD` | `.env` on the local machine, or the container environment | A person |
| Devcontainer variables | `~/Documents/.env` on the host | A person |
| AWS credentials for Terraform | Local machine of the person who applies | A person |

## Protection of files

- `.gitignore` contains `.env`, `.envrc`, `*.tfstate`, and `.terraform/`.
- `.dockerignore` contains `.env`, `*.db`, `instance`, and `*.tfstate*`. Thus these files do not go into the image.
- `.env.example` contains only example values.

## Default values in the code

Some secrets have a default value in the repository. The default value is public.

| Secret | Default | Location |
| --- | --- | --- |
| `SECRET_KEY` | `dev-only-change-me` | `app/config.py`, `.env.example`, `docker-compose.yml` |
| `ADMIN_PASSWORD` | `change-me` | `app/cli.py`, `.env.example`, `docker-compose.yml` |
| PostgreSQL password | `monolit` | `docker-compose.yml` |
| Test `SECRET_KEY` | `test-secret` | `app/config.py`, `TestConfig` only |

If `SECRET_KEY` is not set, the application starts with the default. It does not show an error.

## Limits and known problems

- The AWS access keys have no expiry and no rotation.
- The application starts with a public default `SECRET_KEY`.
- No secret manager. All secrets are environment variables.

See [Known gaps](../known-gaps.md).

## Related documents

- [Respond to a leaked secret](../how-to/respond-to-leaked-secret.md)
- [Rotate the AWS access keys](../how-to/rotate-aws-access-keys.md)
- [Application configuration](../../application/reference/configuration.md)
