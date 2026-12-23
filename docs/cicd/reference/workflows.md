---
title: Workflows
domain: cicd
type: reference
status: current
last-verified: 2026-12-23
sources:
  - .github/workflows/linter.yml
  - .github/workflows/tests.yml
  - .github/workflows/security.yml
  - .github/workflows/build_image.yml
  - .trivy/config.yaml
---

# Workflows

This document gives the details of each workflow in `.github/workflows/`. For the tool versions, see [Tool versions](../../dev-environment/reference/tool-versions.md).

All jobs run on `ubuntu-latest`. The first two steps of each job are the same:

1. `actions/checkout`: gets the code.
2. `Load versions`: adds the content of `.versions` to `$GITHUB_ENV`.

The tables below do not repeat these two steps.

## Linter (linter.yml)

| Item | Value |
| --- | --- |
| Triggers | `workflow_dispatch`. `push` to any branch |
| Path filter | `**.py`, `Dockerfile`, `terraform/**`, `.versions`, `.github/workflows/linter.yml` |
| Permissions | `contents: read` |

### Job python-lint

| Step | Command or action | Result if it fails |
| --- | --- | --- |
| Set up Python | `actions/setup-python` with `PYTHON_VERSION` and a pip cache | Job stops |
| Install Ruff | `pip install "ruff==${RUFF_VERSION}"` | Job stops |
| Ruff check | `ruff check .` | Job stops |
| Ruff format | `ruff format --check .` | Job stops |

### Job dockerfile-lint

| Step | Command or action | Result if it fails |
| --- | --- | --- |
| Cache Hadolint | `actions/cache` for `.hadolint-bin`, key from `HADOLINT_VERSION` | Job continues without cache |
| Install Hadolint | `curl` download from the GitHub release, if the cache is empty. No checksum check | Job stops |
| Hadolint | `hadolint Dockerfile` | Job stops |

The job uses the default Hadolint rules. The repository has no Hadolint configuration file.

### Job terraform-lint

The default work directory is `terraform/ecr`.

| Step | Command or action | Result if it fails |
| --- | --- | --- |
| Set up Terraform | `hashicorp/setup-terraform` with `TERRAFORM_VERSION`, no wrapper | Job stops |
| Set up TFLint | `terraform-linters/setup-tflint` with `TFLINT_VERSION` | Job stops |
| Terraform init | `terraform init -backend=false` | Job stops |
| TFLint init | `tflint --init` | Job stops |
| Terraform format check | `terraform fmt --check -recursive -diff .` in `terraform/` | Job stops |
| Lint Terraform ECR | `tflint --recursive --format compact` | Job stops |

The job does not use AWS credentials. `-backend=false` prevents access to the S3 state.

## Tests (tests.yml)

| Item | Value |
| --- | --- |
| Triggers | `workflow_dispatch`. `push` to any branch |
| Path filter | `**.py` |
| Permissions | `contents: read` |

### Job python-unit-tests

| Step | Command or action | Result if it fails |
| --- | --- | --- |
| Set up Python | `actions/setup-python` with `PYTHON_VERSION` and a pip cache | Job stops |
| Install dependencies | `pip install -r requirements-prod.txt "pytest==${PYTEST_VERSION}"` | Job stops |
| Run tests | `pytest` | Job stops |

The job installs `requirements-prod.txt` and pytest. It does not install `requirements-dev.txt`. For the tests, see [Run the tests](../../application/how-to/run-tests.md).

## Security (security.yml)

| Item | Value |
| --- | --- |
| Triggers | `workflow_dispatch`. `push` to any branch |
| Path filter | none. The workflow starts on each push |
| Permissions | `contents: read`. Each job adds permissions |

### Job secret-scan

| Item | Value |
| --- | --- |
| Permissions | `contents: read`, `pull-requests: write` |
| Checkout | `fetch-depth: 0`. The job gets the full Git history |

| Step | Command or action | Result if it fails |
| --- | --- | --- |
| Run Gitleaks | `gitleaks/gitleaks-action` with `GITLEAKS_VERSION` | Job stops if Gitleaks finds a secret |

Settings of the Gitleaks action:

| Variable | Value | Effect |
| --- | --- | --- |
| `GITLEAKS_ENABLE_COMMENTS` | `false` | No comments on pull requests |
| `GITLEAKS_ENABLE_UPLOAD_ARTIFACT` | `true` | The report is a workflow artifact |
| `GITLEAKS_ENABLE_SUMMARY` | `true` | The report is in the job summary |

The job does not upload SARIF to Code Scanning.

### Job sast

| Item | Value |
| --- | --- |
| Permissions | `contents: read`, `actions: read`, `security-events: write` |

| Step | Command or action | Result if it fails |
| --- | --- | --- |
| Run Semgrep | `docker run` of `semgrep/semgrep:${SEMGREP_VERSION}`, then `semgrep scan` with SARIF output | Job continues (`continue-on-error: true`) |
| Upload SARIF | `github/codeql-action/upload-sarif`, category `semgrep` | Job continues (`continue-on-error: true`) |

Semgrep rule sets: `p/python`, `p/flask`, `p/owasp-top-ten`. These are the same rule sets as in the pre-commit hook.

The Semgrep image is pinned by tag, not by digest.

### Job sca

| Item | Value |
| --- | --- |
| Permissions | `contents: read`, `actions: read`, `security-events: write` |

| Step | Command or action | Result if it fails |
| --- | --- | --- |
| Trivy filesystem scan (report) | `aquasecurity/trivy-action`, `scan-type: fs`, severity CRITICAL and HIGH, SARIF output, `exit-code: 0` | Never fails for a finding |
| Upload Trivy SARIF | `github/codeql-action/upload-sarif`, category `trivy-fs` | Job continues (`continue-on-error: true`) |
| Trivy filesystem scan (gate CRITICAL) | `aquasecurity/trivy-action`, `scan-type: fs`, severity CRITICAL, table output, `exit-code: 1` | Job stops if Trivy finds a CRITICAL finding |

Both Trivy steps use `.trivy/config.yaml` and `ignore-unfixed: true`. Thus Trivy does not report a vulnerability that has no fixed version.

`.trivy/config.yaml` turns on two scanners: `vuln` (vulnerabilities in dependencies) and `misconfig` (bad settings, for example in `Dockerfile` and Terraform files).

## Build Docker Image (build_image.yml)

| Item | Value |
| --- | --- |
| Triggers | `workflow_dispatch`. `push` to `master` |
| Path filter | `Dockerfile`, `requirements-prod.txt`, `app/**`, `wsgi.py`, `entrypoint.sh`, `migrations/**` |
| Workflow permissions | `contents: read`, `actions: write` |
| Environment | `LOCAL_IMAGE: python-monolit` |

### Job build-image

| Item | Value |
| --- | --- |
| Permissions | `contents: read`, `actions: write`, `security-events: write` |

| Step | Command or action | Result if it fails |
| --- | --- | --- |
| Set image SHA tag | The first 7 characters of `GITHUB_SHA` | Job stops |
| Set up QEMU | `docker/setup-qemu-action` | Job stops |
| Set up Docker Buildx | `docker/setup-buildx-action` | Job stops |
| Build image | `docker/build-push-action`, `linux/amd64` only, load into the local Docker, no push. GitHub Actions cache | Job stops |
| Scan image with Trivy | `aquasecurity/trivy-action`, severity CRITICAL, `ignore-unfixed: true`, SARIF output, `exit-code: 1` | Job stops. No push |
| Upload Trivy SARIF | `github/codeql-action/upload-sarif`, category `trivy-image`. Runs also after a failure | Job continues (`continue-on-error: true`) |
| Configure AWS credentials | `aws-actions/configure-aws-credentials` with static access keys | Job stops |
| Mask AWS account id | `::add-mask::` for the account ID | Job stops |
| Login to Amazon ECR | `aws-actions/amazon-ecr-login` | Job stops |
| Build and push image | `docker/build-push-action`, `linux/amd64` and `linux/arm64`, push to ECR. GitHub Actions cache | Job stops |

The image scan does not use `.trivy/config.yaml`.

The second build uses the cache of the first build for `linux/amd64`. The `linux/arm64` image does not go through the scan.

### Repository secrets

| Secret | Use |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | Access key of the IAM user for ECR push |
| `AWS_SECRET_ACCESS_KEY` | Secret key of the same IAM user |
| `AWS_REGION` | AWS region of the ECR repository |
| `AWS_ACCOUNT_ID` | Only for the mask in the logs |
| `ECR_REPOSITORY` | Name of the ECR repository |

The Terraform domain describes the IAM user and the ECR repository.

### Image tag

The workflow pushes one tag: the short commit SHA. It does not push `latest` or a version tag.

## Related documents

- [CI/CD overview](../overview.md)
- [Pipeline flow](pipeline-flow.md)
- [Container image](container-image.md)
