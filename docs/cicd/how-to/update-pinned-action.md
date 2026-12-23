---
title: Update a pinned action
domain: cicd
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - .github/workflows/
  - .github/dependabot.yml
---

# Update a pinned action

Each action in the workflows is pinned to a commit SHA. Use this procedure to change an action to a new version manually.

Dependabot does this update each month. Use this procedure only when you cannot wait for Dependabot.

## Before you start

- The GitHub CLI (`gh`) is installed and logged in.
- You know the new version tag of the action, for example `v7.0.2`.

## Procedure

1. Find all uses of the action:

   ```bash
   rg -n "actions/checkout@" .github/workflows
   ```

2. Get the commit SHA of the new tag:

   ```bash
   gh api repos/<OWNER>/<ACTION>/commits/<TAG> --jq .sha
   ```

   Expected result: a SHA of 40 characters.

   CAUTION: Do not use a tag or a branch name in place of the SHA. A tag can move to a different commit.

3. Replace the old SHA with the new SHA in each file from step 1.
4. Replace the version in the comment after the SHA. Write it without the `v`, for example `# 7.0.2`.
5. Commit the change and push it to a branch.

## Check the result

1. Make sure that each workflow that uses the action starts and passes.
2. Make sure that no file still contains the old SHA:

   ```bash
   rg -n "<OLD_SHA>" .github/workflows
   ```

## If the procedure fails

- If `gh api` returns "No commit found", make sure that the tag exists in the repository of the action.
- If a workflow fails after the update, read the release notes of the action. A major version can change the inputs.

## Related documents

- [Workflows](../reference/workflows.md)
- [Dependabot](../reference/dependabot.md)
