---
title: Pre-commit hooks
domain: dev-environment
type: reference
status: current
last-verified: 2026-12-23
sources:
  - .pre-commit-config.yaml
  - ruff.toml
  - requirements-dev.txt
---

# Pre-commit hooks

This document lists the hooks in `.pre-commit-config.yaml`. The hooks run before each commit, after you install them with `pre-commit install`.

## Hooks

| Hook | Source | Files | What it does |
| --- | --- | --- | --- |
| `trailing-whitespace` | `pre-commit/pre-commit-hooks` | All | Removes spaces at the end of lines |
| `end-of-file-fixer` | `pre-commit/pre-commit-hooks` | All | Adds one new line at the end of a file |
| `check-yaml` | `pre-commit/pre-commit-hooks` | YAML | Checks the YAML syntax |
| `check-added-large-files` | `pre-commit/pre-commit-hooks` | All | Stops the commit of a large file |
| `gitleaks` | `gitleaks/gitleaks` | All | Finds secrets in the staged changes |
| `semgrep` | `semgrep/pre-commit` | Python | SAST scan. See the rules below |
| `ruff` | `astral-sh/ruff-pre-commit` | Python | Lint, with automatic fixes (`--fix`) |
| `ruff-format` | `astral-sh/ruff-pre-commit` | Python | Formats the code |
| `pytest` | local | `app/`, `tests/`, `wsgi.py`, `requirements*` | Runs all tests |
| `tflint` | local | `terraform/` | Lints the Terraform files |

The versions of the hook sources are in [Tool versions](tool-versions.md).

## Semgrep settings

| Setting | Value |
| --- | --- |
| Rule sets | `p/python`, `p/flask`, `p/owasp-top-ten` |
| `--error` | A finding stops the commit |
| Other options | `--disable-version-check`, `--quiet`, `--skip-unknown-extensions` |

The same rule sets run in CI/CD. In the pre-commit hook, a finding stops the commit.

## Local hooks

The two local hooks use `language: system`. Pre-commit does not install their tools.

| Hook | Command | Requirement |
| --- | --- | --- |
| `pytest` | `.local-venv/bin/pytest` | A virtual environment in `.local-venv` with pytest |
| `tflint` | `cd terraform && tflint --init && tflint --recursive` | `tflint` on the `PATH` |

## Ruff settings

`ruff.toml` applies to the hook and to the CI/CD lint.

| Setting | Value |
| --- | --- |
| `line-length` | 120 |
| `target-version` | `py313` |
| `extend-exclude` | `migrations` |
| `select` | `ALL`. This includes the `S` rules (security checks from Bandit) |
| `ignore` | `CPY001`, `D203`, `D213`, `COM812`, `ISC001` |
| Ignored in `tests/**` | `S101` (assert), `PLR2004` (magic values) |

## Related documents

- [Development environment overview](../overview.md)
- [Tool versions](tool-versions.md)
