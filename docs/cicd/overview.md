---
title: CI/CD overview
domain: cicd
type: explanation
status: current
last-verified: 2026-12-23
sources:
  - .github/workflows/linter.yml
  - .github/workflows/tests.yml
  - .github/workflows/security.yml
  - .github/workflows/build_image.yml
  - .github/dependabot.yml
  - .versions
  - Dockerfile
---

# CI/CD overview

## Purpose

This domain describes how the project checks, builds, and publishes the application. It covers the GitHub Actions workflows, the container image, and Dependabot.

This domain explains how the pipeline works. The security domain explains why each security control exists and what to do with a finding.

## How it works

The project has four workflows in `.github/workflows/`. Each workflow starts on a push. Each workflow also has `workflow_dispatch`, so you can start it manually.

| Workflow | File | Starts on |
| --- | --- | --- |
| Linter | `linter.yml` | Push to any branch that changes Python, `Dockerfile`, Terraform, `.versions`, or the workflow file |
| Tests | `tests.yml` | Push to any branch that changes a Python file |
| Security | `security.yml` | Each push to any branch |
| Build Docker Image | `build_image.yml` | Push to `master` that changes the application or the image files |

The workflows are independent. One workflow does not wait for another workflow. Thus `build_image.yml` can push an image to ECR when a lint, a test, or a security job fails.

No workflow starts on a pull request. The checks run only after the push.

For the sequence of the jobs, see [Pipeline flow](reference/pipeline-flow.md).

### Shared patterns

All workflows use these patterns:

- Each workflow loads `.versions` into the job environment. The steps read the tool versions from it.
- Each third-party action is pinned to a commit SHA. A comment gives the version.
- Each workflow sets `contents: read` as the default permission. A job gets more permissions only when it needs them.
- The security scanners write SARIF files. The workflows upload them to GitHub Code Scanning.

### Container image

`build_image.yml` builds the image from `Dockerfile`. It scans the image with Trivy. Then it pushes the image to Amazon ECR with the short commit SHA as the tag. See [Container image](reference/container-image.md).

### Dependency updates

Dependabot opens pull requests for updates each month. See [Dependabot](reference/dependabot.md).

## Components

- `.github/workflows/`: the four workflows. See [Workflows](reference/workflows.md).
- `.github/dependabot.yml`: update settings.
- `Dockerfile` and `.dockerignore`: the application image.
- `.versions`: tool versions. See [Tool versions](../dev-environment/reference/tool-versions.md).

## Limits and known problems

- The workflows are independent. A failed check does not stop the push of the image.
- No workflow starts on a pull request.
- The Semgrep job does not stop the workflow when it finds a problem.
- `build_image.yml` uses static AWS access keys from repository secrets.
- `build_image.yml` scans only the `linux/amd64` image. Then it builds the image again for `linux/amd64` and `linux/arm64` and pushes it. The `linux/arm64` image has no scan.
- A manual start of `build_image.yml` can push an image from any branch.
- The Linter workflow does not start when `ruff.toml` changes.
- The Tests workflow does not start when `requirements-prod.txt` or `.versions` changes.
- The Hadolint job downloads the Hadolint binary without a checksum check.

The security items are in [Known gaps](../security/known-gaps.md).

## Related documents

- [Pipeline flow](reference/pipeline-flow.md)
- [Workflows](reference/workflows.md)
- [Container image](reference/container-image.md)
- [Dependabot](reference/dependabot.md)
