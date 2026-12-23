---
title: ECR stack
domain: terraform
type: reference
status: current
last-verified: 2026-12-23
sources:
  - terraform/ecr/versions.tf
  - terraform/ecr/variables.tf
  - terraform/ecr/terraform.tfvars
  - terraform/ecr/ecr.tf
  - terraform/ecr/ecr-iam.tf
  - terraform/ecr/outputs.tf
  - terraform/ecr/.terraform.lock.hcl
---

# ECR stack

This document gives the settings of the Terraform stack in `terraform/ecr`. For the Terraform and provider versions, see [Tool versions](../../dev-environment/reference/tool-versions.md).

## Backend

| Setting | Value |
| --- | --- |
| Type | `s3` |
| Bucket | `mvtthxw-tf-state` |
| Key | `state/python-monolit-ecr.tfstate` |
| Region | `us-east-1`. Fixed value |
| `encrypt` | `true` |
| `use_lockfile` | `true`. Terraform uses an S3 lock file. No DynamoDB table |

## Provider

| Setting | Value |
| --- | --- |
| Provider | `hashicorp/aws`, exact version |
| Region | Variable `region` |
| Lock file | `.terraform.lock.hcl`, in Git |

Default tags on all resources:

| Tag | Value |
| --- | --- |
| `Owner` | Variable `username` |
| `Repo` | Variable `repo` |
| `Environment` | Variable `environment` |
| `ManagedBy` | `Terraform` |

## Variables

| Variable | Type | Default | Value in `terraform.tfvars` |
| --- | --- | --- | --- |
| `username` | string | none | `mvtthxw` |
| `repo` | string | none | `python-monolit` |
| `region` | string | none | `us-east-1` |
| `environment` | string | none | `dev` |
| `repository_name` | string | none | `app` |
| `image_tag_mutability` | string | `MUTABLE` | `MUTABLE` |
| `scan_on_push` | bool | `true` | `true` |
| `max_image_count` | number | `5` | `10` |

`terraform.tfvars` contains no secret.

## Names

The stack makes the resource names from the variables:

| Resource | Name pattern | Name with the current values |
| --- | --- | --- |
| ECR repository | `<username>-<repo>-<environment>-<repository_name>` | `mvtthxw-python-monolit-dev-app` |
| IAM user | `<username>-<repo>-<environment>-ecr-push` | `mvtthxw-python-monolit-dev-ecr-push` |
| IAM inline policy | Same as the IAM user | `mvtthxw-python-monolit-dev-ecr-push` |

## Resources

### aws_ecr_repository.ecr

| Setting | Value |
| --- | --- |
| `image_tag_mutability` | Variable `image_tag_mutability` |
| `force_delete` | `false`. Terraform cannot delete the repository if it contains images |
| `image_scanning_configuration.scan_on_push` | Variable `scan_on_push` |
| `encryption_configuration.encryption_type` | `AES256`. AWS manages the key |

### aws_ecr_lifecycle_policy.ecr

| Setting | Value |
| --- | --- |
| Rule priority | 1 |
| Tag status | `any` |
| Count type | `imageCountMoreThan`, variable `max_image_count` |
| Action | `expire` |

### aws_iam_user.ecr_push

An IAM user for the CI/CD pipeline. The stack does not create access keys for it.

### aws_iam_user_policy.ecr_push

| Statement | Actions | Resource |
| --- | --- | --- |
| `EcrAuthToken` | `ecr:GetAuthorizationToken` | `*`. AWS requires `*` for this action |
| `EcrPushPull` | `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`, `ecr:PutImage`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`, `ecr:DescribeRepositories`, `ecr:DescribeImages`, `ecr:ListImages` | The ARN of the ECR repository only |

The policy does not allow `ecr:BatchDeleteImage`. The user cannot delete images.

## Outputs

| Output | Value |
| --- | --- |
| `repository_url` | URL of the ECR repository |
| `repository_arn` | ARN of the ECR repository |
| `repository_name` | Name of the ECR repository. Use it for the secret `ECR_REPOSITORY` |
| `registry_id` | AWS account ID of the registry |
| `ecr_push_user_name` | Name of the IAM user |
| `ecr_push_user_arn` | ARN of the IAM user |

## Related documents

- [Terraform overview](../overview.md)
- [Workflows](../../cicd/reference/workflows.md)
