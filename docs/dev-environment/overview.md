---
title: Development environment overview
domain: dev-environment
type: explanation
status: current
last-verified: 2026-12-23
sources:
  - .devcontainer/devcontainer.json
  - .devcontainer/Dockerfile
  - .pre-commit-config.yaml
  - .versions
  - requirements-dev.txt
  - ruff.toml
  - README.md
---

# Development environment overview

## Purpose

This domain describes the tools that a developer uses on the local machine. It covers the devcontainer, the pre-commit hooks, and the tool versions.

## How it works

A developer can work in two ways:

- In the devcontainer. The container has Python, Git, the AWS CLI, Docker, and Terraform.
- On the local machine with a Python virtual environment. The README describes this method.

In the devcontainer, the `postCreateCommand` creates `.venv` and installs `requirements-dev.txt`. This file contains the production packages, pre-commit, Ruff, and pytest.

The pre-commit hooks run checks before each commit. They do the first security checks: Gitleaks finds secrets and Semgrep finds code errors. The CI/CD pipeline runs the same tools again.

The file `.versions` holds the versions of the tools that the CI/CD workflows use. Some versions are also in other files. See [Tool versions](reference/tool-versions.md).

## Components

- `.devcontainer/devcontainer.json`: devcontainer settings. See [Devcontainer](reference/devcontainer.md).
- `.devcontainer/Dockerfile`: base image of the devcontainer.
- `.pre-commit-config.yaml`: pre-commit hooks. See [Pre-commit hooks](reference/pre-commit.md).
- `.versions`: tool versions for CI/CD.
- `requirements-dev.txt`: Python packages for development.
- `ruff.toml`: Ruff settings.

## Limits and known problems

- The devcontainer runs with `--privileged`. The container has full access to the host kernel.
- The devcontainer reads environment variables from `~/Documents/.env` on the host. This path is outside the repository. If the file does not exist, the container does not start.
- The devcontainer mounts `~/.gitconfig` and `~/.cursor` from the host.
- The `postCreateCommand` does not run `pre-commit install`. The developer must install the hooks.
- The `pytest` hook uses `.local-venv/bin/pytest`. The devcontainer creates `.venv`, not `.local-venv`.
- The `tflint` hook needs `tflint` on the machine. The devcontainer does not install `tflint`.
- The Docker-in-Docker feature uses the version `latest`.

The security items are in [Known gaps](../security/known-gaps.md).

## Related documents

- [Devcontainer](reference/devcontainer.md)
- [Pre-commit hooks](reference/pre-commit.md)
- [Tool versions](reference/tool-versions.md)
- [Run the application locally](../application/how-to/run-locally.md)
