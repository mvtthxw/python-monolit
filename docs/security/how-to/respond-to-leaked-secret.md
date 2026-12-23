---
title: Respond to a leaked secret
domain: security
type: how-to
status: current
last-verified: 2026-12-23
sources:
  - app/config.py
  - app/models.py
  - app/cli.py
  - .github/workflows/build_image.yml
  - .github/workflows/security.yml
---

# Respond to a leaked secret

Use this procedure when a secret is in the repository, a log, or an image. A tool or a person can find it.

The repository is public. When a secret is in a pushed commit, think that the secret is known to an attacker.

## Before you start

- You know which secret leaked and where.
- You have access to the system that issued the secret.

## Procedure

1. Revoke or change the secret first.

   CAUTION: Do not remove the secret from the code first. A removed secret still works. The revocation is the only fix.

2. Use the action for the type of secret:

   | Secret | Action |
   | --- | --- |
   | AWS access key | Make the key inactive. See [Rotate the AWS access keys](rotate-aws-access-keys.md) |
   | `SECRET_KEY` | Set a new value in each environment. All sessions stop |
   | Admin password | Set a new password. See step 3 |
   | Other | Revoke it in the system that issued it |

3. To set a new admin password, open the Flask shell:

   ```bash
   flask --app wsgi shell
   ```

   Then run this code. `getpass` keeps the password out of the shell history.

   ```python
   from getpass import getpass
   from werkzeug.security import generate_password_hash
   from app.extensions import db
   from app.models import User
   user = User.query.filter_by(username="<USERNAME>").one()
   user.password_hash = generate_password_hash(getpass())
   db.session.commit()
   ```

4. For an AWS key, look for its use in CloudTrail:

   ```bash
   aws cloudtrail lookup-events \
     --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=<ACCESS_KEY_ID>
   ```

5. Remove the secret from the code and push the change.
6. Close the alert:
   - In GitHub secret scanning, close the alert with the reason "Revoked".
   - If the Gitleaks job still fails on the old commit, add the fingerprint from its report to `.gitleaksignore`.
7. Record the event. Write the date, the secret, the time window of the exposure, and the actions.

## Check the result

1. Make sure that the old secret does not work.
2. Make sure that the systems work with the new secret.
3. Make sure that the Gitleaks job passes.

## If the procedure fails

- If you cannot revoke the secret, ask the owner of the system that issued it. Do not wait.
- Do not rewrite the Git history unless the project owner decides it. A rewrite needs a force push and does not remove copies that other people have.

## Related documents

- [Secrets](../secrets/overview.md)
- [Rotate the AWS access keys](rotate-aws-access-keys.md)
