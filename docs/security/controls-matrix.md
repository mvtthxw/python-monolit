---
title: Security controls matrix
domain: security
type: reference
status: current
last-verified: 2026-12-23
sources:
  - .pre-commit-config.yaml
  - .github/workflows/security.yml
  - .github/workflows/build_image.yml
  - .github/workflows/linter.yml
  - .github/dependabot.yml
  - .trivy/config.yaml
  - terraform/ecr/ecr.tf
  - Dockerfile
  - app/__init__.py
  - app/decorators.py
  - app/cli.py
---

# Security controls matrix

This document lists each security control, where it runs, and what it does with a finding. For the steps of each workflow, see [Workflows](../cicd/reference/workflows.md).

Mode values:

- **Block**: the control stops the commit, the job, or the push.
- **Report**: the control shows the finding and does not stop anything.

## Pipeline controls

| ID | Control | Tool | Stage | Scope | Mode | Results |
| --- | --- | --- | --- | --- | --- | --- |
| C-01 | Secret detection | Gitleaks | Pre-commit | Staged changes | Block | Terminal |
| C-02 | Secret detection | Gitleaks | CI, `security.yml` | Commits of the push. Full history on a manual start (action default, not checked in a run) | Block (job) | Job summary, artifact |
| C-03 | Secret detection | GitHub secret scanning | GitHub | Repository and history | Report | Security tab |
| C-04 | Secret push protection | GitHub push protection | GitHub, on push | Pushed commits | Block (push) | Push error |
| C-05 | SAST | Semgrep | Pre-commit | Staged Python files | Block | Terminal |
| C-06 | SAST | Semgrep | CI, `security.yml` | Repository | Report | Code Scanning, category `semgrep` |
| C-07 | SAST rules in the linter | Ruff `S` rules | Pre-commit and CI, `linter.yml` | Python files | Block | Terminal, job log |
| C-08 | SCA | Trivy `vuln`, filesystem | CI, `security.yml` | Lock and requirements files | Report (HIGH, CRITICAL) | Code Scanning, category `trivy-fs` |
| C-09 | SCA gate | Trivy `vuln`, filesystem | CI, `security.yml` | Same as C-08 | Block (job) on CRITICAL | Job log |
| C-10 | IaC and Dockerfile settings | Trivy `misconfig`, filesystem | CI, `security.yml` | Dockerfiles, Terraform | Same as C-08 and C-09 | Same as C-08 and C-09 |
| C-11 | Image vulnerabilities | Trivy image | CI, `build_image.yml` | `linux/amd64` image | Block (push) on CRITICAL | Code Scanning, category `trivy-image` |
| C-12 | Registry scan | ECR scan on push | Amazon ECR | Each pushed image | Report | AWS console. No notification |
| C-13 | Dockerfile lint | Hadolint | CI, `linter.yml` | `Dockerfile` | Block (job) | Job log |
| C-14 | Terraform lint | TFLint | Pre-commit and CI, `linter.yml` | `terraform/` | Block | Terminal, job log |
| C-15 | Dependency updates | Dependabot version updates | GitHub, each month | pip, actions, Docker, Terraform | Pull request | Pull requests |

All Trivy controls use `ignore-unfixed: true`. Trivy does not show a vulnerability that has no fixed version.

## Build and runtime controls

| ID | Control | Where | Effect |
| --- | --- | --- | --- |
| C-20 | Actions pinned by SHA | `.github/workflows/` | A moved tag cannot change an action |
| C-21 | Base image pinned by digest | `Dockerfile` | A changed tag cannot change the base image |
| C-22 | Central tool versions | `.versions` | All workflows use the same versions |
| C-23 | Least privilege for the workflow token | `permissions` in each workflow | Default `contents: read` |
| C-24 | Non-root user in the image | `Dockerfile` | The process runs as UID 1010 |
| C-25 | Small build context | `.dockerignore` | `.env`, `*.db`, and `.git` do not go into the image |
| C-26 | Push-only IAM policy | `terraform/ecr/ecr-iam.tf` | The CI user can push and pull one repository. It cannot delete images |
| C-27 | ECR encryption | `terraform/ecr/ecr.tf` | `AES256` |

## Application controls

| ID | Control | Where | Effect |
| --- | --- | --- | --- |
| C-30 | CSRF tokens on HTML forms | `app/__init__.py` | Not on the JSON API |
| C-31 | Password hashes | `app/cli.py`, `app/blueprints/auth.py` | Werkzeug hash |
| C-32 | Admin access check | `app/decorators.py` | Each `/admin` route |
| C-33 | Readiness check without error details | `app/blueprints/health.py` | The 503 response does not show the error |

For the application, see [Application overview](../application/overview.md).

## Controls that do not exist

| Control | Status |
| --- | --- |
| DAST | None |
| SBOM | None |
| Image signature or provenance | None |
| Scheduled scan | None. All scans start on a push |
| Dependabot alerts and security updates | Off |
| Branch protection or rulesets on `master` | None |
| Pull request checks | None. No workflow starts on a pull request |

See [Known gaps](known-gaps.md).

## Related documents

- [Security overview](overview.md)
- [Pipeline flow](../cicd/reference/pipeline-flow.md)
