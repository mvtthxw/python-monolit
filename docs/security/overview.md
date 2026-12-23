---
title: Security overview
domain: security
type: explanation
status: current
last-verified: 2026-12-23
sources:
  - .pre-commit-config.yaml
  - .github/workflows/security.yml
  - .github/workflows/build_image.yml
  - .github/workflows/linter.yml
  - .github/dependabot.yml
  - .trivy/config.yaml
  - terraform/ecr/ecr.tf
  - Dockerfile
---

# Security overview

## Purpose

This domain explains the security controls of the project. It tells why each control exists, what it finds, and what to do with a finding.

The CI/CD domain tells how the workflows run. This domain does not repeat those details. It links to them.

## How it works

### Shift-left model

The project puts security checks at four stages. An early stage finds a problem at a lower cost. A later stage finds the problems that an earlier stage did not find.

```mermaid
flowchart LR
    dev[Developer machine]
    precommit[Pre-commit hooks]
    ci[CI workflows]
    registry[Amazon ECR]
    github[GitHub settings]

    dev --> precommit --> ci --> registry
    github -.-> ci
```

| Stage | Controls | Can a person skip it? |
| --- | --- | --- |
| Developer machine | Devcontainer, Ruff in the editor | Yes |
| Pre-commit hooks | Gitleaks, Semgrep, Ruff, TFLint | Yes. The hooks are not installed automatically, and `git commit --no-verify` skips them |
| CI workflows | Gitleaks, Semgrep, Trivy (filesystem and image), Ruff, Hadolint, TFLint | No. But a failed check does not stop the image push, except the Trivy image scan |
| Amazon ECR | Scan on push | No. Nobody gets a notification |
| GitHub settings | Secret scanning, push protection | No |

For the full list, see [Security controls matrix](controls-matrix.md).

### Areas

| Area | Question that it answers | Document |
| --- | --- | --- |
| SCA | Do the dependencies have known vulnerabilities? | [SCA](sca/overview.md) |
| SAST | Does our code have security errors? | [SAST](sast/overview.md) |
| Secrets | Is a secret in the code or in the Git history? | [Secrets](secrets/overview.md) |
| Container and IaC | Do the image, the Dockerfiles, and the Terraform files have bad settings? | [Container and IaC](container-iac/overview.md) |
| Supply chain | Can an attacker change a component that the build uses? | [Supply chain](supply-chain/overview.md) |
| Vulnerability management | What do we do with a finding, and how fast? | [Vulnerability management](vulnerability-management/policy.md) |

### Where the results go

- Semgrep, Trivy filesystem, and Trivy image write SARIF. The workflows upload it to GitHub Code Scanning. The results are in the Security tab of the repository.
- Gitleaks writes its report to the job summary and to a workflow artifact.
- A gate step writes its result to the job log.
- ECR keeps its scan results in AWS.

### GitHub settings

These settings are not in the repository files. The values come from the GitHub API on 2026-12-23.

| Setting | Value |
| --- | --- |
| Repository visibility | Public |
| Secret scanning | On |
| Push protection | On |
| Dependabot alerts | Off |
| Dependabot security updates | Off |
| Branch protection on `master` | None |
| Rulesets | None |

## Limits and known problems

The project has controls at each stage. But the controls do not depend on each other, and only one control stops the release. For the full list, see [Known gaps](known-gaps.md).

## Related documents

- [Security controls matrix](controls-matrix.md)
- [Known gaps](known-gaps.md)
- [Pipeline flow](../cicd/reference/pipeline-flow.md)
