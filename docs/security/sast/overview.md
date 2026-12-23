---
title: SAST
domain: security
type: explanation
status: current
last-verified: 2026-12-23
sources:
  - .github/workflows/security.yml
  - .github/workflows/linter.yml
  - .pre-commit-config.yaml
  - ruff.toml
  - app/config.py
---

# Static application security testing (SAST)

## Purpose

SAST finds security errors in the code of the project. Examples are SQL injection, unsafe deserialization, and a secret in the code. SAST reads the code. It does not run the application.

## How it works

The project uses two SAST tools.

| Tool | Rules | Pre-commit | CI |
| --- | --- | --- | --- |
| Semgrep | `p/python`, `p/flask`, `p/owasp-top-ten` | Block, Python files only | Report, all files. SARIF to Code Scanning |
| Ruff `S` rules | Security rules from Bandit, part of `select = ["ALL"]` | Block | Block, in `linter.yml` |

### Semgrep

Semgrep uses public rule sets from the Semgrep registry. The rule sets have rules for Python, for Flask, and for the OWASP Top 10.

In CI, Semgrep scans all files, not only Python. For example, it found a Terraform problem in `terraform/ecr/ecr.tf`. In the pre-commit hook, Semgrep scans only Python files.

In CI, the Semgrep step has `continue-on-error: true`. Thus a finding does not stop the workflow. The finding goes to Code Scanning.

### Ruff S rules

Ruff includes the rules of Bandit with the prefix `S`. The project selects all Ruff rules. Thus the `S` rules are active. A finding stops the commit and the Linter workflow.

### Exceptions in the code

| Location | Rule | Reason in the comment |
| --- | --- | --- |
| `app/config.py`, line 24 | `S105` (hard-coded password) | `test-only key` |
| `tests/**` | `S101` (assert) | Set in `ruff.toml` for all tests |

The code has no `nosemgrep` comment and no `.semgrepignore` file.

### Current findings

On 2026-12-23, Code Scanning had one open Semgrep finding: `aws-ecr-mutable-image-tags` in `terraform/ecr/ecr.tf`. The finding is open since 2026-08-30.

## Limits and known problems

- Semgrep in CI is report-only.
- The Semgrep rules in the pre-commit hook and in CI are the same, but the file types are different.
- Semgrep uses public rule sets. The project has no custom rules for its own code.
- SAST does not find errors in logic or access control, for example the missing authentication of the JSON API.

See [Known gaps](../known-gaps.md).

## Related documents

- [Workflows](../../cicd/reference/workflows.md)
- [Pre-commit hooks](../../dev-environment/reference/pre-commit.md)
- [Add an exception](../how-to/add-exception.md)
