---
title: Add an exception
domain: security
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - app/config.py
  - ruff.toml
  - .trivy/config.yaml
  - .github/workflows/security.yml
---

# Add an exception

Stop a tool from reporting a finding that you accepted. Each tool has its own syntax. Add an exception only after a triage.

## Before you start

- You did the triage. The result is Accept, False positive, or Not applicable. See [Triage a finding](triage-finding.md).
- You know the rule ID of the finding.
- You know the expiry date. See the proposed rules in [Vulnerability management policy](../vulnerability-management/policy.md).

## Procedure

1. Find the tool in the table below.
2. Add the exception in the location that the table shows.
3. Write the reason, the alert number, and the expiry date in a comment next to the exception.

   CAUTION: Only Trivy can stop an exception on a date. For the other tools, the exception stays until a person removes it.

4. Run the scan locally and make sure that the finding does not appear. See [Run the security scans locally](run-scans-locally.md).
5. Commit the exception in a separate commit. Write the alert number in the commit message.

| Tool | Location | Syntax |
| --- | --- | --- |
| Trivy, vulnerability or misconfiguration | `.trivyignore` in the repository root | One ID on each line. Add `exp:YYYY-MM-DD` to set an expiry date |
| Semgrep | The line of the finding | `# nosemgrep: <RULE_ID>` at the end of the first line of the finding |
| Gitleaks | The line of the finding, or `.gitleaksignore` | `# gitleaks:allow` at the end of the line. Or the fingerprint from the report in `.gitleaksignore` |
| Ruff `S` rules | The line of the finding | `# noqa: <RULE> - <REASON>` |
| Hadolint | The line before the instruction | `# hadolint ignore=<RULE>` |
| Any tool in Code Scanning | GitHub | Dismiss the alert. See [Triage a finding](triage-finding.md) |

Example for `.trivyignore`:

```text
# Alert 10: ECR tags are MUTABLE. Accepted until the OIDC change. Owner: <NAME>
AWS-0031 exp:2027-03-31
```

Example for Ruff, from `app/config.py`:

```python
SECRET_KEY = "test-secret"  # noqa: S105 - test-only key
```

## Check the result

1. Push the commit.
2. Make sure that the workflow does not show the finding.
3. Make sure that the alert in Code Scanning has the state `fixed` or `dismissed`.

## If the procedure fails

- If Trivy still shows the finding, make sure that `.trivyignore` is in the directory where the scan starts. The workflows start Trivy in the repository root.
- If a Semgrep exception has no effect, move the comment. Put it on the first line of the finding.

## Related documents

- [Vulnerability management policy](../vulnerability-management/policy.md)
- [Known gaps](../known-gaps.md)
