---
title: Terraform overview
domain: terraform
type: explanation
status: current
last-verified: 2026-12-23
sources:
  - terraform/ecr/
  - .github/workflows/linter.yml
  - .github/workflows/build_image.yml
  - .github/workflows/security.yml
  - .github/dependabot.yml
  - .pre-commit-config.yaml
---

# Terraform overview

## Purpose

This domain describes the AWS resources that Terraform manages. At this time, the project has one Terraform stack: `terraform/ecr`. It creates the container registry for the application image and the IAM user that pushes the image.

## How it works

### One stack

The stack `terraform/ecr` creates these resources:

- One ECR repository for the application image.
- One lifecycle policy that keeps only the latest images.
- One IAM user for the CI/CD pipeline.
- One inline IAM policy that lets this user push and pull images in this repository only.

For the details of each resource, see [ECR stack](reference/ecr-stack.md).

### State

Terraform keeps its state in an S3 bucket. The backend uses encryption and an S3 lock file. The stack does not create this bucket. Someone created it before, outside this repository.

### Apply

No workflow runs `terraform plan` or `terraform apply`. A person runs Terraform from a local machine with AWS credentials. See [Plan and apply a change](how-to/plan-and-apply.md).

### Checks

| Check | Where | Source |
| --- | --- | --- |
| `terraform fmt --check` | Linter workflow | `.github/workflows/linter.yml` |
| TFLint | Linter workflow and pre-commit hook | `linter.yml`, `.pre-commit-config.yaml` |
| Trivy misconfiguration scan | Security workflow | `.github/workflows/security.yml` |
| Provider updates | Dependabot, each month | `.github/dependabot.yml` |

### Link to CI/CD

`build_image.yml` uses the access keys of the IAM user to push the image. A person creates these keys manually and adds them to the repository secrets. See [Connect the pipeline to ECR](how-to/connect-pipeline-to-ecr.md).

## Components

- `terraform/ecr/versions.tf`: Terraform version, provider version, S3 backend, default tags.
- `terraform/ecr/variables.tf`: input variables.
- `terraform/ecr/terraform.tfvars`: values of the variables. This file is in Git.
- `terraform/ecr/ecr.tf`: ECR repository and lifecycle policy.
- `terraform/ecr/ecr-iam.tf`: IAM user and policy.
- `terraform/ecr/outputs.tf`: outputs.
- `terraform/ecr/.terraform.lock.hcl`: provider lock file with hashes. This file is in Git.

## Limits and known problems

- No workflow runs `terraform plan`. A reviewer cannot see the effect of a change before the apply.
- The S3 state bucket is not in code.
- The pipeline uses an IAM user with static access keys. Terraform does not create or rotate the keys.
- The ECR repository uses `MUTABLE` tags. A push can replace an image that has the same tag.
- The lifecycle policy counts all images, with or without a tag. When the count is more than the limit, ECR deletes the oldest images, also an image that is in use.
- The repository has no `.tflint.hcl`. TFLint uses only its default rules. The AWS rule set is not active.
- The variables have no validation. For example, `image_tag_mutability` accepts any string.
- The backend region is a fixed value in `versions.tf`. It does not use the variable `region`.

The security items are in [Known gaps](../security/known-gaps.md).

## Related documents

- [ECR stack](reference/ecr-stack.md)
- [Plan and apply a change](how-to/plan-and-apply.md)
- [Connect the pipeline to ECR](how-to/connect-pipeline-to-ecr.md)
- [Add a Terraform stack](how-to/add-stack.md)
