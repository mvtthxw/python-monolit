---
title: Supply chain security
domain: security
type: explanation
status: current
last-verified: 2026-12-23
sources:
  - .github/workflows/
  - .github/dependabot.yml
  - .versions
  - Dockerfile
  - requirements-prod.txt
  - .pre-commit-config.yaml
  - .devcontainer/devcontainer.json
  - docker-compose.yml
  - terraform/ecr/.terraform.lock.hcl
---

# Supply chain security

## Purpose

The build uses many components that the project does not write: actions, images, packages, and tools. An attacker can change one of these components and get access to the build or to the image. This document describes how the project controls these components.

## How it works

### Pinning

A pin by hash or digest prevents a silent change. A pin by version tag does not, because the owner can move the tag.

| Component | Pin type | Location |
| --- | --- | --- |
| GitHub actions | Commit SHA | `.github/workflows/` |
| Application base image | `sha256` digest | `Dockerfile` |
| Terraform provider | Exact version and hashes in the lock file | `terraform/ecr/versions.tf`, `.terraform.lock.hcl` |
| Direct Python dependencies | Exact version, no hash | `requirements-prod.txt` |
| Indirect Python dependencies | None | |
| Semgrep image in CI | Version tag | `security.yml` |
| Trivy, TFLint, Terraform in CI | Version from `.versions` | Workflows |
| Hadolint binary in CI | Version from `.versions`, no checksum | `linter.yml` |
| Pre-commit hooks | Version tag (`rev`) | `.pre-commit-config.yaml` |
| PostgreSQL image | Major version tag | `docker-compose.yml` |
| Devcontainer base image and features | Tag | `.devcontainer/` |

### Updates

Dependabot updates the actions, the base image digest, the pip packages, and the Terraform provider each month. It waits 7 days after a release before it suggests it. This delay gives time to find a bad release.

Dependabot does not update `.versions` or the pre-commit hooks. See [Tool versions](../../dev-environment/reference/tool-versions.md).

### Workflow token

Each workflow sets `contents: read` as the default. A job gets more permissions only when it needs them. Thus a compromised step in most jobs cannot write to the repository.

## Things that the project does not do

- It does not create an SBOM for the image.
- It does not sign the image.
- It does not create build provenance, for example SLSA attestations.
- It does not use `--require-hashes` for pip.
- It does not check the checksum of the Hadolint binary.

## Limits and known problems

See [Known gaps](../known-gaps.md).

## Related documents

- [Dependabot](../../cicd/reference/dependabot.md)
- [Update a pinned action](../../cicd/how-to/update-pinned-action.md)
