---
title: Documentation index
domain: meta
type: reference
status: current
last-verified: 2026-12-09
---

# Documentation index

This documentation describes the python-monolit project. The project has one application and its delivery environment.

The documentation has six domains and one shared domain. Each domain has its own directory.

## Domains

| Domain | Directory | Content | Status |
| --- | --- | --- | --- |
| Shared rules | `meta/` | Writing guide, glossary, templates | Current |
| Application | [`application/`](application/overview.md) | Flask application, database, tests | Current |
| Development environment | [`dev-environment/`](dev-environment/overview.md) | Devcontainer, pre-commit, tool versions | Current |
| CI/CD | [`cicd/`](cicd/overview.md) | GitHub Actions workflows, image build | Current |
| Terraform | [`terraform/`](terraform/overview.md) | AWS resources for the image registry | Current |
| Security | [`security/`](security/overview.md) | Controls, policies, tradeoff analyses | Current. Tradeoff analyses not written |
| Platform | `platform/` | Kubernetes (planned) | Not written |

## Find the right domain

- To learn how the application works, read `application/`.
- To set up a local tool, read `dev-environment/`.
- To learn how a pipeline works, read `cicd/`.
- To change an AWS resource, read `terraform/`.
- To learn why a security control exists, or what to do with a finding, read `security/`.
- To learn about Kubernetes, read `platform/`. This domain is planned.

## Document types

Each domain uses the same types of document.

- **Overview** (`overview.md`) explains the domain.
- **Reference** (`reference/`) gives facts, for example files, parameters, and endpoints.
- **How-to** (`how-to/`) gives the steps for one task.
- **Decision** (`decisions/`) records a choice and its alternatives.

A domain creates a subdirectory only when it has content for it.

## Rules for all documents

1. Write each fact in one place. Other documents link to that place.
2. The `cicd/` domain explains how a pipeline works. The `security/` domain explains why a control exists and what to do with a finding. Do not copy text between them.
3. Point each statement about the repository to a file path.
4. Write in English that follows ASD-STE100. Read `meta/ste-writing-guide.md` before you write.

## Shared rules

- [STE writing guide](meta/ste-writing-guide.md)
- [Glossary](meta/glossary.md)
- [Templates](meta/templates/)

The domain overview pages are linked here when they exist.
