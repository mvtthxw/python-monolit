---
title: SCA
domain: security
type: explanation
status: current
last-verified: 2026-12-23
sources:
  - .github/workflows/security.yml
  - .github/workflows/build_image.yml
  - .github/dependabot.yml
  - .trivy/config.yaml
  - requirements-prod.txt
  - requirements-dev.txt
  - terraform/ecr/ecr.tf
---

# Software composition analysis (SCA)

## Purpose

SCA finds known vulnerabilities in the components that the project uses. Most of the code in the image comes from dependencies, not from the project. Thus a vulnerability in a dependency is a large risk.

## How it works

The project uses three SCA controls and one update control.

| Control | What it scans | When | Mode |
| --- | --- | --- | --- |
| Trivy filesystem (`vuln`) | `requirements-prod.txt`, `requirements-dev.txt`, and other dependency files in the repository | Each push | Report HIGH and CRITICAL. Block on CRITICAL |
| Trivy image | The Python packages and the Alpine packages in the built image | Push to `master` with image changes | Block the push on CRITICAL |
| ECR scan on push | Each image in ECR | Each push to ECR | Report in AWS |
| Dependabot version updates | `pip`, `github-actions`, `docker`, `terraform` | Each month | Pull request |

### Two Trivy scans

The filesystem scan reads the dependency files. It sees only the packages that the files name.

The image scan reads the installed packages in the image. It also sees the operating system packages of the Alpine base image and the indirect Python dependencies.

### Indirect dependencies

`requirements-prod.txt` pins only the direct dependencies. Pip selects the versions of the indirect dependencies at build time. Examples of indirect dependencies are Werkzeug, Jinja2, SQLAlchemy, and Alembic.

Thus the filesystem scan does not see the exact version of an indirect dependency. Only the image scan sees it.

### Unfixed vulnerabilities

All Trivy scans use `ignore-unfixed: true`. A vulnerability that has no fixed version does not appear in the SARIF report or in the gate. The project does not record these vulnerabilities in a different place.

### Update and detection

Dependabot version updates keep the dependencies new. They do not tell you about a vulnerability. Dependabot alerts and Dependabot security updates are off for this repository. Thus only Trivy finds vulnerabilities, and only when a workflow starts.

## Limits and known problems

- No scheduled scan. A new CVE in an unchanged dependency stays unknown until the next push.
- Dependabot alerts are off.
- Indirect dependencies are not pinned. Two builds can contain different versions.
- The `linux/arm64` image has no scan.
- Nobody gets a notification about ECR scan results.
- `ignore-unfixed` hides vulnerabilities that have no fix.

See [Known gaps](../known-gaps.md).

## Related documents

- [Workflows](../../cicd/reference/workflows.md)
- [Vulnerability management](../vulnerability-management/policy.md)
- [Triage a finding](../how-to/triage-finding.md)
