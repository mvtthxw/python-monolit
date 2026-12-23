---
title: Change a tool version
domain: cicd
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - .versions
  - .pre-commit-config.yaml
  - requirements-dev.txt
  - .devcontainer/devcontainer.json
  - .github/workflows/
---

# Change a tool version

Change the version of a CI/CD tool, for example Trivy or Semgrep. Some versions are in more than one file. Change all of them together.

## Before you start

- Find the tool in [Tool versions](../../dev-environment/reference/tool-versions.md). Write down each location of its version.

## Procedure

1. Change the version in `.versions`.
2. Change the version in each other location from the table in "Tool versions".

   CAUTION: Do not run `pre-commit autoupdate`. This command changes all hooks, not only the hook that you want to change.

3. If you changed `.pre-commit-config.yaml`, run all hooks:

   ```bash
   pre-commit run --all-files
   ```

4. If you changed `requirements-dev.txt`, install the packages again:

   ```bash
   pip install -r requirements-dev.txt
   ```

5. If you changed the devcontainer, rebuild the devcontainer.
6. Commit all changes in one commit. Push the commit to a branch.

## Check the result

A change of `.versions` starts only the Linter and Security workflows. The Tests and Build Docker Image workflows do not start.

1. Make sure that the Linter and Security workflows pass.
2. If the tool is pytest, start the Tests workflow manually. See [Start a workflow manually](run-workflow-manually.md).
3. If the tool is Trivy, start the Build Docker Image workflow manually only on `master`. Trivy also scans the image in that workflow.
4. Make sure that the version in the log of the workflow is the new version.

## If the procedure fails

- If the workflow cannot download the tool, make sure that the version exists. Some tools use a `v` before the version in the download URL. The workflows add the `v` when it is necessary.
- If a scanner shows new findings, the new version can have new rules. Do the triage of the findings. See [Triage a finding](../../security/how-to/triage-finding.md).

## Related documents

- [Tool versions](../../dev-environment/reference/tool-versions.md)
- [Workflows](../reference/workflows.md)
