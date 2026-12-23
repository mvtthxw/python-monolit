---
title: Start a workflow manually
domain: cicd
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - .github/workflows/linter.yml
  - .github/workflows/tests.yml
  - .github/workflows/security.yml
  - .github/workflows/build_image.yml
---

# Start a workflow manually

All four workflows have the `workflow_dispatch` trigger. Use this procedure to start a workflow without a push.

## Before you start

- The GitHub CLI (`gh`) is installed and logged in. You can also use the Actions tab in GitHub.
- You have write access to the repository.

## Procedure

1. Select the workflow file: `linter.yml`, `tests.yml`, `security.yml`, or `build_image.yml`.

   CAUTION: `build_image.yml` pushes an image to ECR from the branch that you select. Start it only on `master`.

2. Start the workflow:

   ```bash
   gh workflow run <WORKFLOW_FILE> --ref <BRANCH>
   ```

3. Show the latest run of the workflow:

   ```bash
   gh run list --workflow <WORKFLOW_FILE> --limit 1
   ```

4. Follow the run until it stops:

   ```bash
   gh run watch <RUN_ID>
   ```

## Check the result

1. Make sure that the status of the run is `completed` and the result is `success`.
2. For a security workflow, open the Security tab in GitHub. Make sure that the new SARIF results are there.

## If the procedure fails

- If `gh workflow run` returns HTTP 403, make sure that you have write access.
- If a run fails, show the log of the failed steps:

  ```bash
  gh run view <RUN_ID> --log-failed
  ```

## Related documents

- [Workflows](../reference/workflows.md)
- [Pipeline flow](../reference/pipeline-flow.md)
