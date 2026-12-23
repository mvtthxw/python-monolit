---
title: Rotate the AWS access keys
domain: security
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - terraform/ecr/ecr-iam.tf
  - terraform/ecr/outputs.tf
  - .github/workflows/build_image.yml
---

# Rotate the AWS access keys

Replace the access key of the CI IAM user without a stop of the pipeline. Use this procedure after a leak, or as a regular task.

The project has no rotation interval. A proposal is 90 days.

## Before you start

- You have AWS credentials that can manage the access keys of the IAM user.
- The GitHub CLI (`gh`) and `jq` are installed. You have admin access to the GitHub repository.
- You know the name of the IAM user. Get it with `terraform output -raw ecr_push_user_name` in `terraform/ecr`.

## Procedure

1. Set the user name in the shell:

   ```bash
   USER_NAME="<IAM_USER_NAME>"
   ```

2. List the keys of the user:

   ```bash
   aws iam list-access-keys --user-name "$USER_NAME"
   ```

   Expected result: one key. Write down its `AccessKeyId`. This is the old key.

3. Create a new key and keep it only in a shell variable:

   CAUTION: The command output contains the secret key. Do not write it to a file or to the terminal.

   ```bash
   KEY_JSON="$(aws iam create-access-key --user-name "$USER_NAME")"
   ```

4. Put the new key into the repository secrets:

   ```bash
   gh secret set AWS_ACCESS_KEY_ID --body "$(jq -r .AccessKey.AccessKeyId <<<"$KEY_JSON")"
   gh secret set AWS_SECRET_ACCESS_KEY --body "$(jq -r .AccessKey.SecretAccessKey <<<"$KEY_JSON")"
   unset KEY_JSON
   ```

5. Start `build_image.yml` on `master`. See [Start a workflow manually](../../cicd/how-to/run-workflow-manually.md).
6. Make sure that the step "Login to Amazon ECR" passes.
7. Make the old key inactive:

   ```bash
   aws iam update-access-key --user-name "$USER_NAME" --access-key-id <OLD_KEY_ID> --status Inactive
   ```

8. Start `build_image.yml` again. Make sure that it passes.
9. Delete the old key:

   ```bash
   aws iam delete-access-key --user-name "$USER_NAME" --access-key-id <OLD_KEY_ID>
   ```

## Check the result

1. Make sure that the user has only one key:

   ```bash
   aws iam list-access-keys --user-name "$USER_NAME"
   ```

2. Make sure that the AWS console shows a recent last use for the new key.

## If the procedure fails

- If step 3 returns `LimitExceeded`, the user already has two keys. Delete the key that is not in use first.
- If the pipeline fails after step 7, make the old key active again. Then check the repository secrets.

## Related documents

- [Secrets](../secrets/overview.md)
- [Connect the pipeline to ECR](../../terraform/how-to/connect-pipeline-to-ecr.md)
