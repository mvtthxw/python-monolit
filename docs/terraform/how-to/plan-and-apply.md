---
title: Plan and apply a change
domain: terraform
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - terraform/ecr/
  - .pre-commit-config.yaml
---

# Plan and apply a change

Use this procedure to change the AWS resources of a stack. No workflow applies Terraform. You apply it from your machine.

## Before you start

- Terraform is installed. For the version, see [Tool versions](../../dev-environment/reference/tool-versions.md).
- TFLint is installed.
- You have AWS credentials with access to the state bucket and to the resources of the stack.
- Your change is in a branch.

## Procedure

1. Go to the directory of the stack:

   ```bash
   cd terraform/ecr
   ```

2. Make sure that your AWS credentials are for the correct account:

   ```bash
   aws sts get-caller-identity
   ```

3. Initialize the stack:

   ```bash
   terraform init
   ```

4. Check the format and the lint:

   ```bash
   terraform fmt -check -recursive
   tflint --init
   tflint --recursive
   ```

5. Create a plan and save it in a file:

   ```bash
   terraform plan -out=tfplan
   ```

6. Read the plan.

   CAUTION: If the plan shows `destroy` or `must be replaced`, stop. Find the cause before you continue. A replaced ECR repository loses all its images.

7. Apply the saved plan:

   ```bash
   terraform apply tfplan
   ```

8. Remove the plan file:

   ```bash
   rm tfplan
   ```

   CAUTION: Do not commit a plan file. A plan file can contain sensitive values.

9. Push the branch and merge the change.

## Check the result

1. Make sure that the plan shows no changes:

   ```bash
   terraform plan
   ```

   Expected result: `No changes. Your infrastructure matches the configuration.`

## If the procedure fails

- If `terraform init` cannot read the state, make sure that you have access to the S3 bucket.
- If the state is locked, make sure that no other person runs Terraform. Do not remove the lock while another run is active.
- If the provider hash does not agree with the lock file, do not change the lock file manually. Run `terraform init -upgrade` only for a new provider version.

## Related documents

- [ECR stack](../reference/ecr-stack.md)
- [Terraform overview](../overview.md)
