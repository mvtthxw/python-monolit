---
title: Pipeline flow
domain: cicd
type: reference
status: current
last-verified: 2026-12-23
sources:
  - .github/workflows/linter.yml
  - .github/workflows/tests.yml
  - .github/workflows/security.yml
  - .github/workflows/build_image.yml
---

# Pipeline flow

This document shows which workflows start for a push, and what each workflow produces.

## Diagram

```mermaid
flowchart LR
    push[Push]
    pushMaster[Push to master]

    subgraph linter [linter.yml]
        pythonLint[python-lint]
        dockerfileLint[dockerfile-lint]
        terraformLint[terraform-lint]
    end

    subgraph tests [tests.yml]
        unitTests[python-unit-tests]
    end

    subgraph security [security.yml]
        secretScan[secret-scan]
        sast[sast]
        sca[sca]
    end

    subgraph build [build_image.yml]
        buildLocal[Build amd64 image]
        trivyImage[Trivy image scan]
        pushEcr[Build amd64 and arm64, push]
        buildLocal --> trivyImage --> pushEcr
    end

    codeScanning[GitHub Code Scanning]
    ecr[Amazon ECR]

    push --> linter
    push --> tests
    push --> security
    pushMaster --> build

    sast -->|SARIF| codeScanning
    sca -->|SARIF| codeScanning
    trivyImage -->|SARIF| codeScanning
    pushEcr --> ecr
```

A push starts the Linter, Tests, and Security workflows. Each workflow has path filters, except Security. A push to `master` can also start the Build Docker Image workflow. The four workflows run in parallel. No workflow waits for another workflow.

Only `build_image.yml` has a sequence of dependent steps. If the Trivy image scan fails, the workflow does not push the image.

## Which workflow starts for a change

| Change | Linter | Tests | Security | Build Docker Image |
| --- | --- | --- | --- | --- |
| Python file in `app/` | Yes | Yes | Yes | Yes, on `master` |
| Python file in `tests/` | Yes | Yes | Yes | No |
| `Dockerfile` | Yes | No | Yes | Yes, on `master` |
| `requirements-prod.txt` | No | No | Yes | Yes, on `master` |
| `migrations/**` (Python) | Yes | Yes | Yes | Yes, on `master` |
| `entrypoint.sh` | No | No | Yes | Yes, on `master` |
| `terraform/**` | Yes | No | Yes | No |
| `.versions` | Yes | No | Yes | No |
| `ruff.toml` | No | No | Yes | No |
| Documentation only | No | No | Yes | No |

## Gates and reports

A gate stops the job when it finds a problem. A report shows the problem but does not stop the job.

| Workflow | Job or step | Type |
| --- | --- | --- |
| Linter | Ruff check, Ruff format, Hadolint, Terraform format, TFLint | Gate |
| Tests | pytest | Gate |
| Security | Gitleaks | Gate |
| Security | Semgrep | Report |
| Security | Trivy filesystem scan, CRITICAL and HIGH | Report |
| Security | Trivy filesystem scan, CRITICAL | Gate |
| Build Docker Image | Trivy image scan, CRITICAL | Gate for the push |

A gate in Linter, Tests, or Security does not stop Build Docker Image. For the details of each step, see [Workflows](workflows.md).

## Related documents

- [CI/CD overview](../overview.md)
- [Workflows](workflows.md)
