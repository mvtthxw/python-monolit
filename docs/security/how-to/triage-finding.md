---
title: Triage a finding
domain: security
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - .github/workflows/security.yml
  - .github/workflows/build_image.yml
---

# Triage a finding

Decide what to do with one finding from Semgrep, Trivy, or Ruff. For a secret, use [Respond to a leaked secret](respond-to-leaked-secret.md).

## Before you start

- You have read access to the Security tab of the repository.
- The GitHub CLI (`gh`) is installed and logged in.
- Read the triage results in [Vulnerability management policy](../vulnerability-management/policy.md).

## Procedure

1. List the open alerts in Code Scanning:

   ```bash
   gh api "repos/<OWNER>/<REPO>/code-scanning/alerts?state=open" \
     --jq '.[] | [.number, .tool.name, .rule.id, .most_recent_instance.location.path] | @tsv'
   ```

2. Select one alert. Write down the tool, the rule, the file, and the severity.
3. Read the description of the rule and the code at the location.
4. For a dependency finding, answer these questions:
   - Is the package in the production image, or only in development?
   - Does a fixed version exist?
   - Does the project use the vulnerable function?
5. For a code or settings finding, answer these questions:
   - Can an attacker reach this code or this setting?
   - Does a different control already block the attack?
6. Select one result: Fix, Accept, False positive, or Not applicable.
7. Do the action for the result. Use the table below.
8. If the finding shows a gap in a control, add it to [Known gaps](../known-gaps.md).

| Result | Action |
| --- | --- |
| Fix | Make the change in a branch. Push it. The alert closes after the next scan |
| Accept | Add an exception with a reason and an expiry date. See [Add an exception](add-exception.md) |
| False positive | Dismiss the alert with the command below and the reason `false positive` |
| Not applicable | Dismiss the alert with the reason `used in tests` or `won't fix` |

Command to dismiss an alert:

```bash
gh api -X PATCH "repos/<OWNER>/<REPO>/code-scanning/alerts/<NUMBER>" \
  -f state=dismissed \
  -f dismissed_reason="false positive" \
  -f dismissed_comment="<REASON>"
```

CAUTION: Always write a comment when you dismiss an alert. An alert without a reason cannot be checked later.

## Check the result

1. Make sure that the alert has the state `fixed` or `dismissed`.
2. For a fix, make sure that the workflow passes after your push.

## If the procedure fails

- If the alert stays open after a fix, make sure that the workflow that found it ran again. Some workflows have path filters.
- If the gate fails but Code Scanning shows nothing, read the job log. The gate steps write only to the log.

## Related documents

- [Vulnerability management policy](../vulnerability-management/policy.md)
- [Run the security scans locally](run-scans-locally.md)
