---
title: Connect the pipeline to ECR
domain: terraform
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - terraform/ecr/outputs.tf
  - terraform/ecr/ecr-iam.tf
  - .github/workflows/build_image.yml
---

# Connect the pipeline to ECR

Use this procedure after the first apply of the ECR stack. It creates the access keys of the IAM user and adds the repository secrets for `build_image.yml`.

For a key rotation, see [Rotate the AWS access keys](../../security/how-to/rotate-aws-access-keys.md).

## Before you start

- You applied the stack. See [Plan and apply a change](plan-and-apply.md).
- You have AWS credentials that can create access keys for the IAM user.
- The GitHub CLI (`gh`) and `jq` are installed. You have admin access to the GitHub repository.

## Procedure

1. Go to the directory of the stack:

   ```bash
   cd terraform/ecr
   ```

2. Add the secrets that come from the Terraform outputs:

   ```bash
   gh secret set ECR_REPOSITORY --body "$(terraform output -raw repository_name)"
   gh secret set AWS_ACCOUNT_ID --body "$(terraform output -raw registry_id)"
   gh secret set AWS_REGION --body "<REGION>"
   ```

3. Create an access key and keep it only in a shell variable:

   CAUTION: The command output contains the secret key. Do not write it to a file or to the terminal.

   ```bash
   KEY_JSON="$(aws iam create-access-key --user-name "$(terraform output -raw ecr_push_user_name)")"
   ```

4. Add the access key to the repository secrets:

   ```bash
   gh secret set AWS_ACCESS_KEY_ID --body "$(jq -r .AccessKey.AccessKeyId <<<"$KEY_JSON")"
   gh secret set AWS_SECRET_ACCESS_KEY --body "$(jq -r .AccessKey.SecretAccessKey <<<"$KEY_JSON")"
   ```

5. Remove the shell variable:

   ```bash
   unset KEY_JSON
   ```

## Check the result

1. Make sure that the repository has the five secrets:

   ```bash
   gh secret list
   ```

2. Start `build_image.yml` on `master`. See [Start a workflow manually](../../cicd/how-to/run-workflow-manually.md).
3. Make sure that the step "Login to Amazon ECR" passes.
4. Make sure that the new image is in ECR:

   ```bash
   aws ecr describe-images --repository-name "$(terraform output -raw repository_name)"
   ```

## If the procedure fails

- If `create-access-key` returns `LimitExceeded`, the user has two keys. Delete the key that is not in use.
- If the login to ECR fails, make sure that `AWS_REGION` is the region of the repository.

## Related documents

- [ECR stack](../reference/ecr-stack.md)
- [Workflows](../../cicd/reference/workflows.md)
