---
title: Tool versions
domain: dev-environment
type: reference
status: current
last-verified: 2026-12-23
sources:
  - .versions
  - requirements-dev.txt
  - requirements-prod.txt
  - .pre-commit-config.yaml
  - .devcontainer/devcontainer.json
  - Dockerfile
  - docker-compose.yml
  - terraform/ecr/versions.tf
  - .github/dependabot.yml
---

# Tool versions

This document is the source for tool versions in the documentation. Other documents link to it. Do not write a tool version in another document.

## The file .versions

The CI/CD workflows load `.versions` into the environment of each job. Each workflow reads the version of a tool from it.

## Versions and their locations

Some versions are in more than one file. When you change a version, change it in each location in the row.

| Tool | Version | `.versions` | Other locations |
| --- | --- | --- | --- |
| Python | 3.13 | `PYTHON_VERSION` | Devcontainer feature `python`. `Dockerfile` base image `python:3.13-alpine`. `ruff.toml` `target-version` |
| Ruff | 0.16.0 | `RUFF_VERSION` | `requirements-dev.txt`. Pre-commit `ruff-pre-commit` rev `v0.16.0` |
| pytest | 8.4.1 | `PYTEST_VERSION` | `requirements-dev.txt` |
| Hadolint | 2.15.1 | `HADOLINT_VERSION` | none |
| Terraform | 1.15.9 | `TERRAFORM_VERSION` | Devcontainer feature `terraform`. `terraform/ecr/versions.tf` `required_version >= 1.15.9` |
| TFLint | 0.64.0 | `TFLINT_VERSION` | none. The pre-commit hook uses the local `tflint` of any version |
| Gitleaks | 8.30.1 | `GITLEAKS_VERSION` | Pre-commit `gitleaks` rev `v8.30.1` |
| Semgrep | 1.175.0 | `SEMGREP_VERSION` | Pre-commit `semgrep/pre-commit` rev `v1.175.0` |
| Trivy | 0.76.1 | `TRIVY_VERSION` | none |
| pre-commit | 4.6.1 | none | `requirements-dev.txt` |
| pre-commit-hooks | 5.0.0 | none | Pre-commit rev `v5.0.0` |
| PostgreSQL (Compose) | 16 | none | `docker-compose.yml` image `postgres:16-alpine`. Not pinned by digest |
| AWS provider | 6.70.0 | none | `terraform/ecr/versions.tf` |

The application packages are in `requirements-prod.txt`. Each package has a fixed version.

## Automatic updates

Dependabot (`.github/dependabot.yml`) updates these ecosystems each month: `pip`, `github-actions`, `docker`, and `terraform`.

The Dependabot configuration does not include `.versions`, `.pre-commit-config.yaml`, or the devcontainer. Thus, if Dependabot changes Ruff or pytest in `requirements-dev.txt`, the other locations do not change. You must change them manually.

## Related documents

- [Development environment overview](../overview.md)
- [Pre-commit hooks](pre-commit.md)
