---
title: Add a Terraform stack
domain: terraform
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - terraform/ecr/versions.tf
  - .github/workflows/linter.yml
  - .github/dependabot.yml
  - .pre-commit-config.yaml
---

# Add a Terraform stack

Use this procedure to add a new stack in a new directory under `terraform/`. The CI/CD checks and Dependabot do not find a new stack automatically.

## Before you start

- You know the name of the stack, for example `network`.
- You have access to the S3 state bucket.

## Procedure

1. Create the directory `terraform/<STACK>`.
2. Copy `terraform/ecr/versions.tf` to the new directory.
3. In the new `versions.tf`, change the backend `key` to `state/python-monolit-<STACK>.tfstate`.

   CAUTION: Each stack must have its own key. Two stacks with the same key overwrite the state of each other.

4. Add `variables.tf`, `terraform.tfvars`, the resources, and `outputs.tf`.

   CAUTION: Do not put a secret in `terraform.tfvars`. This file is in Git.

5. In `.github/workflows/linter.yml`, add the new stack to the job `terraform-lint`. Add a `terraform init -backend=false` step and a `tflint` step for the new directory.
6. In `.github/dependabot.yml`, add a `terraform` entry with `directory: /terraform/<STACK>`. Use the same settings as the `ecr` entry.
7. Apply the stack. See [Plan and apply a change](plan-and-apply.md).
8. Commit all files, including `.terraform.lock.hcl`.

## Check the result

1. Make sure that the Linter workflow runs TFLint for the new directory.
2. Make sure that the Security workflow passes. Trivy scans all Terraform files.
3. Add the stack to the Terraform overview and write its reference document.

## Notes

- The format check in the Linter workflow and the pre-commit `tflint` hook already include all directories under `terraform/`.

## Related documents

- [Terraform overview](../overview.md)
- [Plan and apply a change](plan-and-apply.md)
