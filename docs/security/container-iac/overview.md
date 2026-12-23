---
title: Container and IaC security
domain: security
type: explanation
status: current
last-verified: 2026-12-23
sources:
  - Dockerfile
  - .devcontainer/Dockerfile
  - .devcontainer/devcontainer.json
  - .trivy/config.yaml
  - .github/workflows/linter.yml
  - .github/workflows/security.yml
  - terraform/ecr/ecr.tf
  - terraform/ecr/ecr-iam.tf
---

# Container and IaC security

## Purpose

This document describes the checks for the container images and for the infrastructure code. A bad setting in these files can give an attacker more access than a code error.

## How it works

| Tool | Files | Stage | Mode |
| --- | --- | --- | --- |
| Hadolint | `Dockerfile` | CI, `linter.yml` | Block (job) |
| Trivy `misconfig` | All Dockerfiles and Terraform files | CI, `security.yml` | Report HIGH and CRITICAL. Block on CRITICAL |
| TFLint | `terraform/` | Pre-commit and CI | Block |
| Semgrep | Terraform files, with the public rule sets | CI, `security.yml` | Report |

Hadolint checks only the application `Dockerfile`. It does not check `.devcontainer/Dockerfile`. Trivy checks both files.

TFLint uses only its default rules. The repository has no `.tflint.hcl`, so the AWS rule set is not active.

## Hardening of the application image

The application image has these protections. For the details, see [Container image](../../cicd/reference/container-image.md).

- The base image is pinned by digest.
- A multi-stage build keeps the build tools out of the final image.
- The process runs as a non-root user, UID 1010.
- The image does not contain `.env`, the tests, or the Git data.

These protections do not exist:

- The `app` user owns the application files. The process can change its own code.
- The image has no read-only file system setting. The runtime platform must set it.

## Infrastructure settings

| Setting | Value | Risk |
| --- | --- | --- |
| ECR tag mutability | `MUTABLE` | A push can replace an image with the same tag |
| ECR encryption | `AES256` | AWS manages the key. No customer key |
| ECR scan on push | On | No notification |
| IAM user for CI | Static access keys | A leaked key works until a person deletes it |
| IAM policy for CI | Push and pull, one repository | Low. The user cannot delete images |

## Current findings

On 2026-12-23, Code Scanning had these open findings in this area:

| Alert | Tool | Rule | File | Open since |
| --- | --- | --- | --- | --- |
| 10 | Trivy | `AWS-0031` ECR tags should not be mutable | `terraform/ecr/ecr.tf` | 2026-10-31 |
| 8 | Trivy | `DS-0002` Image user should not be root | `.devcontainer/Dockerfile` | 2026-10-31 |
| 3 | Semgrep | `aws-ecr-mutable-image-tags` | `terraform/ecr/ecr.tf` | 2026-08-30 |

Alerts 10 and 3 are the same problem, found by two tools.

## Devcontainer

The devcontainer is not part of the production system. But it runs on the developer machine with these settings:

- `--privileged`. The container has full access to the host kernel.
- The default user of the image is `root` (alert 8). The devcontainer uses `remoteUser: vscode` for the session.
- The devcontainer mounts `~/.gitconfig` and `~/.cursor` from the host.

## Limits and known problems

See [Known gaps](../known-gaps.md).

## Related documents

- [ECR stack](../../terraform/reference/ecr-stack.md)
- [Devcontainer](../../dev-environment/reference/devcontainer.md)
