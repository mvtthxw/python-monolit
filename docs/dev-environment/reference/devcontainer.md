---
title: Devcontainer
domain: dev-environment
type: reference
status: current
last-verified: 2026-12-23
sources:
  - .devcontainer/devcontainer.json
  - .devcontainer/Dockerfile
---

# Devcontainer

This document gives the settings of the devcontainer.

## Image

| Item | Value |
| --- | --- |
| Base image | `mcr.microsoft.com/devcontainers/base:jammy` (Ubuntu 22.04). Not pinned by digest |
| APT packages | `sudo`, `curl`, `ca-certificates`, `git`, `docker.io` |
| Work directory | `/workspace` |
| User | `vscode` |

## Features

| Feature | Version setting |
| --- | --- |
| `ghcr.io/devcontainers/features/python:1` | Fixed. See [Tool versions](tool-versions.md) |
| `ghcr.io/devcontainers/features/git:1` | default |
| `ghcr.io/devcontainers/features/aws-cli:1` | default |
| `ghcr.io/devcontainers/features/docker-in-docker:2` | `latest`, with Moby |
| `ghcr.io/devcontainers/features/terraform:1` | Fixed. See [Tool versions](tool-versions.md) |

The `:1` and `:2` tags are major versions of each feature. They are not pinned by digest.

## Container start options

| Option | Value | Effect |
| --- | --- | --- |
| `--env-file` | `${localEnv:HOME}/Documents/.env` | Loads environment variables from a file on the host |
| `--add-host` | `host.docker.internal:host-gateway` | The container can reach the host |
| `--privileged` | | The container has full access to the host kernel |

## Mounts

| Source on the host | Target in the container |
| --- | --- |
| The repository | `/workspace` |
| `~/.gitconfig` | `/home/vscode/.gitconfig` |
| `~/.cursor` | `/home/vscode/.cursor` |

## Other settings

| Setting | Value |
| --- | --- |
| `postCreateCommand` | Creates `.venv`, upgrades pip, installs `requirements-dev.txt` |
| `remoteEnv.PATH` | Adds `/workspace/.venv/bin` |
| `forwardPorts` | `5000` (Flask development server) |
| `shutdownAction` | `stopContainer` |
| Editor extensions | `ms-python.python`, `ms-python.vscode-pylance`, `charliermarsh.ruff` |

## Tools that are not in the devcontainer

The CI/CD workflows or the pre-commit hooks use these tools. The devcontainer does not install them:

- `tflint`
- Hadolint
- Trivy

Pre-commit installs its own copies of Gitleaks, Semgrep, and Ruff.

## Related documents

- [Development environment overview](../overview.md)
- [Tool versions](tool-versions.md)
