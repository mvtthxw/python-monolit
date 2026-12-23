---
title: Dependabot
domain: cicd
type: reference
status: current
last-verified: 2026-12-23
sources:
  - .github/dependabot.yml
---

# Dependabot

Dependabot opens pull requests that update dependencies. The settings are in `.github/dependabot.yml`.

## Ecosystems

| Ecosystem | Directory | What it updates |
| --- | --- | --- |
| `pip` | `/` | `requirements-prod.txt`, `requirements-dev.txt` |
| `github-actions` | `/` | Action SHAs and version comments in `.github/workflows/` |
| `docker` | `/` | Base image in `Dockerfile` |
| `terraform` | `/terraform/ecr` | Provider versions |

## Settings

All four ecosystems use the same settings.

| Setting | Value | Effect |
| --- | --- | --- |
| `schedule.interval` | `monthly` | Dependabot checks for updates one time each month |
| `open-pull-requests-limit` | `1` | A maximum of one open pull request for each ecosystem |
| `cooldown.default-days` | `7` | Dependabot ignores a release that is less than 7 days old |

## Limits

- Dependabot does not update `.versions`, `.pre-commit-config.yaml`, or the devcontainer. See [Tool versions](../../dev-environment/reference/tool-versions.md).
- No workflow starts on a pull request. Thus the checks run on the Dependabot branch after the push, not as pull request checks.
- With a limit of one open pull request, a second update waits until the first pull request closes.

Security updates from Dependabot alerts are a different GitHub function. The repository settings control them. This file does not.

## Related documents

- [CI/CD overview](../overview.md)
