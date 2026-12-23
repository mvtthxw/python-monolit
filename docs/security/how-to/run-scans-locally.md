---
title: Run the security scans locally
domain: security
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - .versions
  - .pre-commit-config.yaml
  - .trivy/config.yaml
  - .github/workflows/security.yml
  - .github/workflows/build_image.yml
  - .github/workflows/linter.yml
---

# Run the security scans locally

Run the same scans as CI before you push. The commands use the tool versions from `.versions`.

## Before you start

- Docker is installed and running.
- Pre-commit is installed. It is in `requirements-dev.txt`.
- You have network access. Semgrep downloads its rules, and Trivy downloads its database.

## Procedure

1. Go to the root directory of the repository.
2. Load the tool versions into the shell:

   ```bash
   set -a; source .versions; set +a
   ```

3. Run all pre-commit hooks on all files:

   ```bash
   pre-commit run --all-files
   ```

   Expected result: each hook shows `Passed`. This step includes Gitleaks, Semgrep, Ruff, and TFLint.

4. Run Semgrep on all files, as in CI:

   ```bash
   docker run --rm -v "$PWD:/src" -w /src "semgrep/semgrep:${SEMGREP_VERSION}" \
     semgrep scan --config p/python --config p/flask --config p/owasp-top-ten
   ```

5. Run the Trivy filesystem scan, as in CI:

   ```bash
   docker run --rm -v "$PWD:/src" -w /src "aquasec/trivy:${TRIVY_VERSION}" \
     fs --config .trivy/config.yaml .
   ```

6. Build the image:

   ```bash
   docker build -t python-monolit:local .
   ```

7. Run the Trivy image scan, as in CI:

   CAUTION: The Docker socket gives the container full control of Docker on your machine. Use only an image that you trust.

   ```bash
   docker run --rm -v /var/run/docker.sock:/var/run/docker.sock "aquasec/trivy:${TRIVY_VERSION}" \
     image --severity CRITICAL --ignore-unfixed python-monolit:local
   ```

8. Run Hadolint:

   ```bash
   docker run --rm -i "hadolint/hadolint:v${HADOLINT_VERSION}" < Dockerfile
   ```

## Check the result

1. Make sure that no step shows a CRITICAL finding.
2. Make sure that no hook shows `Failed`.
3. Compare the HIGH findings with the open alerts in Code Scanning.

## If the procedure fails

- If Docker cannot find an image tag, make sure that the version in `.versions` exists for that image.
- If the Trivy scan stops with a database error, run it again. Trivy downloads its database at each run in a new container.
- If a hook cannot find `tflint` or `.local-venv/bin/pytest`, see [Pre-commit hooks](../../dev-environment/reference/pre-commit.md).

## Related documents

- [Triage a finding](triage-finding.md)
- [Workflows](../../cicd/reference/workflows.md)
