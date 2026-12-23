---
title: Known gaps
domain: security
type: reference
status: current
last-verified: 2026-12-23
sources:
  - app/__init__.py
  - app/config.py
  - app/cli.py
  - app/services.py
  - app/blueprints/reservations.py
  - requirements-prod.txt
  - .github/workflows/
  - .github/dependabot.yml
  - .gitignore
  - Dockerfile
  - .devcontainer/
  - .pre-commit-config.yaml
  - docker-compose.yml
  - terraform/ecr/
---

# Known gaps

This document lists the known security gaps of the project. It records facts. It does not fix them.

The priority is a proposal. The project owner must confirm it. The values are:

- **High**: an attacker can use the gap now, or the gap removes a control.
- **Medium**: the gap makes an attack easier, or it hides a problem.
- **Low**: the gap is a weak point in an area with a small effect.

Some items come from GitHub settings. These settings are not in the repository files. The values are from the GitHub API on 2026-12-23.

## Application

| ID | Gap | Evidence | Priority |
| --- | --- | --- | --- |
| KG-01 | The JSON API has no authentication. `GET /api/reservations` shows the name and email of each guest | `app/blueprints/reservations.py` | High |
| KG-02 | Any client can create a reservation through the API. The API has no CSRF protection and no rate limit | `app/__init__.py`, `csrf.exempt` | Medium |
| KG-03 | The application starts with a public default `SECRET_KEY` if the variable is not set | `app/config.py` | Medium |
| KG-04 | The default admin password is `change-me` in `seed` and in Docker Compose | `app/cli.py`, `docker-compose.yml` | Medium |
| KG-05 | The login has no rate limit and no lockout | `app/blueprints/auth.py`, `requirements-prod.txt` | Medium |
| KG-06 | The application sets no security headers and no session cookie flags, for example `SESSION_COOKIE_SECURE` | `app/config.py`, `app/__init__.py` | Medium |
| KG-07 | Two requests at the same time can create overlapping reservations. The code does not lock rows | `app/services.py` | Low |

## CI/CD and GitHub

| ID | Gap | Evidence | Priority |
| --- | --- | --- | --- |
| KG-10 | The workflows are independent. A failed lint, test, Gitleaks, or Semgrep check does not stop the image push | `.github/workflows/` | High |
| KG-11 | `master` has no branch protection and no rulesets. No workflow starts on a pull request | GitHub API, `.github/workflows/` | High |
| KG-12 | Semgrep in CI is report-only | `security.yml`, `continue-on-error: true` | Medium |
| KG-13 | The `linux/arm64` image has no scan | `build_image.yml` | Medium |
| KG-14 | A manual start of `build_image.yml` can push an image from any branch | `build_image.yml`, `workflow_dispatch` | Medium |
| KG-15 | No scheduled scan. A new CVE stays unknown until the next push | `.github/workflows/`, no `schedule` | Medium |
| KG-16 | Dependabot alerts and Dependabot security updates are off | GitHub API | Medium |
| KG-17 | The path filters skip some changes. `ruff.toml` does not start the Linter. `requirements-prod.txt` does not start the Tests | `linter.yml`, `tests.yml` | Low |

## Cloud and IaC

| ID | Gap | Evidence | Priority |
| --- | --- | --- | --- |
| KG-20 | The pipeline uses static AWS access keys of an IAM user. The keys have no expiry and no rotation | `build_image.yml`, `terraform/ecr/ecr-iam.tf` | High |
| KG-21 | ECR tags are `MUTABLE`. Code Scanning alerts 10 and 3 | `terraform/ecr/terraform.tfvars`, `ecr.tf` | Medium |
| KG-22 | No `terraform plan` in CI. A person applies from a local machine | `.github/workflows/` | Medium |
| KG-23 | The S3 state bucket is not in code | `terraform/ecr/versions.tf` | Low |
| KG-24 | TFLint has no AWS rule set | No `.tflint.hcl` | Low |
| KG-25 | The lifecycle policy can delete an image that is in use | `terraform/ecr/ecr.tf` | Low |
| KG-26 | `tfplan` files are not in `.gitignore` | `.gitignore` | Low |
| KG-27 | Nobody gets a notification about ECR scan results | `terraform/ecr/ecr.tf` | Low |

## Supply chain

| ID | Gap | Evidence | Priority |
| --- | --- | --- | --- |
| KG-30 | Indirect Python dependencies are not pinned. No hashes | `requirements-prod.txt` | Medium |
| KG-31 | No SBOM for the image | `build_image.yml` | Medium |
| KG-32 | No image signature and no build provenance | `build_image.yml` | Medium |
| KG-33 | The Hadolint binary is downloaded without a checksum check | `linter.yml` | Low |
| KG-34 | Some images are pinned by tag, not by digest: Semgrep in CI, PostgreSQL in Compose, the devcontainer base image | `security.yml`, `docker-compose.yml`, `.devcontainer/Dockerfile` | Low |

## Container

| ID | Gap | Evidence | Priority |
| --- | --- | --- | --- |
| KG-40 | The `app` user owns the application files in the image. The process can change its own code | `Dockerfile` | Low |
| KG-41 | The devcontainer runs with `--privileged`. Its image user is `root` (Code Scanning alert 8) | `.devcontainer/` | Low |

## Process

| ID | Gap | Evidence | Priority |
| --- | --- | --- | --- |
| KG-50 | No accepted vulnerability management process: no owner, no time limits, no exception register | [Policy](vulnerability-management/policy.md) | Medium |
| KG-51 | Three Code Scanning alerts are open since 2026-08-30 and 2026-10-31. Nobody did the triage | GitHub API | Medium |
| KG-52 | `ignore-unfixed` hides vulnerabilities that have no fix. The project does not record them | `.trivy/config.yaml`, workflows | Low |
| KG-53 | The pre-commit hooks are optional. The devcontainer does not install them | `.devcontainer/devcontainer.json` | Low |
| KG-54 | No DAST | `.github/workflows/` | Low |

## How to update this list

1. When you find a new gap, add a row with the next free ID in the correct group.
2. When you fix a gap, remove the row. Write the ID in the commit message.
3. Do not use an ID again.

## Related documents

- [Security controls matrix](controls-matrix.md)
- [Vulnerability management policy](vulnerability-management/policy.md)
