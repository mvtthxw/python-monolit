---
title: Glossary
domain: meta
type: reference
status: current
last-verified: 2026-12-23
---

# Glossary

This glossary lists the terms that the documents use. It gives the meaning of each term in this project.

Categories: **Dictionary** (STE Dictionary word with its project meaning), **TN** (technical name), **TV** (technical verb). See `ste-writing-guide.md`.

Add a term to this glossary before you use it in a document. Keep the list in alphabetical order.

| Term | Meaning in this project | Category |
| --- | --- | --- |
| Action | A reusable step for GitHub Actions, for example `actions/checkout`. | TN |
| ADR | Architecture decision record. A document that records one decision, its reasons, and its alternatives. | TN |
| Alembic | A tool that changes a database schema with migration files. Flask-Migrate uses it. | TN |
| Alpine | A small Linux distribution. The base image of the application image uses it. | TN |
| ARN | Amazon Resource Name. The unique identifier of an AWS resource. | TN |
| Backend | The location where Terraform keeps its state. This project uses an S3 bucket. | TN |
| Blueprint | A Flask module that groups related routes. | TN |
| Buildx | The Docker build tool that can build an image for more than one CPU architecture. | TN |
| CI/CD | Continuous integration and continuous delivery. The automatic build, test, and delivery of the project. | TN |
| CloudTrail | The AWS service that records the API calls in an AWS account. | TN |
| Code Scanning | The GitHub function that shows SARIF results in the Security tab of the repository. | TN |
| CSRF | Cross-site request forgery. An attack that sends a request from the browser of a user without the consent of that user. | TN |
| CVE | Common Vulnerabilities and Exposures. A public identifier for one known vulnerability, for example `CVE-2026-12345`. | TN |
| DAST | Dynamic application security testing. A test that attacks a running application from the outside. | TN |
| Dependabot | A GitHub service that opens pull requests to update dependencies. | TN |
| Devcontainer | A container that holds the development tools. VS Code and Cursor can open the project in it. | TN |
| Digest | A hash that identifies one image. A digest does not change. A tag can change. | TN |
| ECR | Amazon Elastic Container Registry. The AWS service that stores the container images. | TN |
| Exception | A recorded decision that a tool must not report one finding. It has a reason and, if possible, an expiry date. | TN |
| False positive | A finding that reports a problem that does not exist. | TN |
| Finding | One result of a security tool. A finding can be a vulnerability, a secret, or a bad setting. | TN |
| Flask | The Python web framework of the application. | TN |
| Flask-Migrate | A Flask extension that runs Alembic migrations with `flask db` commands. | TN |
| Gate | A check in a pipeline that stops the build when the check fails. | TN |
| Gitleaks | A tool that finds secrets in files and in Git history. | TN |
| Gunicorn | The HTTP server that runs the application in the container. | TN |
| Hadolint | A tool that checks a Dockerfile for errors and bad practices. | TN |
| Health check | An endpoint that shows that the process runs. In this project: `/health`. | TN |
| Hook | A script that a tool runs at a specified event, for example before a commit. | TN |
| IaC | Infrastructure as code. The description of infrastructure in files, for example Terraform files. | TN |
| IAM | AWS Identity and Access Management. The AWS service that controls who can do what. | TN |
| Job | A group of steps in a GitHub Actions workflow. A job runs on one runner. | TN |
| Kustomize | A tool that builds Kubernetes manifests from a base and overlays. | TN |
| Lifecycle policy | An ECR rule that deletes old images automatically. | TN |
| Lint | A check of code or configuration for errors and style problems. | TN |
| Migration | A file that changes the database schema from one version to the next version. | TN |
| OIDC | OpenID Connect. A protocol that lets a workflow get short-lived credentials without a stored key. | TN |
| OWASP Top 10 | A public list of the ten most important risks for web applications. | TN |
| Path filter | A list of file paths in a workflow trigger. The workflow starts only if a push changes one of these paths. | TN |
| Pinning | The use of a fixed version, hash, or digest instead of a version that can change. | TN |
| Pipeline | The sequence of automatic checks and builds that run for a change. | TN |
| PostgreSQL | The database that Docker Compose uses. | TN |
| Pre-commit | A tool that runs checks on the local machine before a commit. | TN |
| QEMU | An emulator. Buildx uses it to build an image for a different CPU architecture. | TN |
| Readiness check | An endpoint that shows that the application can serve requests. In this project: `/ready`. It checks the database. | TN |
| Report-only | A check that shows results but does not stop the build. | TN |
| Rotation | The replacement of a secret with a new secret, and the removal of the old secret. | TN |
| Ruff | A Python linter and code formatter. | TN |
| Runner | The machine that runs a job of a workflow. This project uses `ubuntu-latest`. | TN |
| SARIF | Static Analysis Results Interchange Format. A file format for the results of analysis tools. | TN |
| SAST | Static application security testing. A check of the source code for security errors, without a running application. | TN |
| SBOM | Software bill of materials. A list of the components in a piece of software. | TN |
| SCA | Software composition analysis. A check of the dependencies for known vulnerabilities. | TN |
| Secret | A value that gives access, for example a password, a key, or a token. | Dictionary |
| Seed | The `flask seed` command. It adds the admin user and sample rooms. | TN |
| Semgrep | A SAST tool. It matches code against rules. | TN |
| Severity | The level of risk of a finding. This project uses the Trivy levels, for example HIGH and CRITICAL. | TN |
| Shift-left | The practice of doing security checks early in the development process. | TN |
| SQLAlchemy | The Python library that maps the models to database tables. | TN |
| SQLite | A file database. The local development setup uses it. | TN |
| Stack | One directory under `terraform/` with its own state. | TN |
| State | The Terraform file that records the resources that Terraform manages. | TN |
| Supply chain | All the components, tools, and services that the build uses. | Dictionary |
| Terraform | A tool that creates cloud resources from IaC files. | TN |
| tflint | A tool that checks Terraform files for errors. | TN |
| Triage | The decision about what to do with a finding: fix it, accept it, or reject it. | TN |
| Trivy | A scanner for vulnerabilities, bad settings, and secrets. | TN |
| Virtual environment | A directory with its own Python packages, for example `.venv`. | TN |
| VM | Vulnerability management. The process that finds, rates, fixes, and tracks vulnerabilities. | TN |
| Vulnerability | A weakness in software that an attacker can use. | Dictionary |
| Werkzeug | The Flask library that the application uses to make and check password hashes. | TN |
| Workflow | A GitHub Actions file in `.github/workflows/`. A workflow defines jobs and their triggers. | TN |

## Open points

- Confirm each term that has the category Dictionary against the STE Dictionary.
- Decide which of the terms with the category TN the specification allows as technical verbs.
