# 05: Secrets and OIDC to Cloud

## Secrets and variables
| | Secret | Variable |
|---|--------|----------|
| Use for | passwords, tokens, keys | non-sensitive config (region, app name) |
| Visible in UI after saving | no | yes |
| Log masking | yes | no |
| Access | `${{ secrets.NAME }}` | `${{ vars.NAME }}` |

**Scopes** (narrowest wins): environment > repository > organization.

```yaml
steps:
  - run: ./deploy.sh
    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}
      REGION:    ${{ vars.AWS_REGION }}
```
Set via UI (Settings > Secrets and variables) or CLI:
```bash
gh secret set API_TOKEN --env production
gh variable set AWS_REGION --body "ap-south-1"
```

### Rules
- Secrets are **not** passed to workflows from forks' PRs (by design)
- Never `echo` a secret; GitHub masks exact values, but encoded or transformed values can leak
- Use **environment secrets** for production, protected by required reviewers
- Rotate regularly; use the least privileged credential

## Better than secrets: OIDC (no stored cloud keys)
Long-lived `AWS_ACCESS_KEY_ID` in GitHub secrets can leak and never expire. With **OpenID Connect**, the workflow requests a short-lived token from GitHub, and AWS exchanges it for temporary credentials.

```
Workflow --(GitHub OIDC token)--> AWS STS --(temporary creds, ~1h)--> Workflow
```

### Setup on AWS (once)
1. IAM > Identity providers > Add provider: `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`
2. Create an IAM role with a **trust policy** that limits who can assume it:
```json
{
  "Effect": "Allow",
  "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:environment:production"
    }
  }
}
```
The `sub` condition is critical: it restricts the role to one repo (and branch or environment). A wide `repo:my-org/*` is a common mistake.
3. Attach a **least-privilege** permissions policy to the role.

### Workflow
```yaml
permissions:
  id-token: write       # required to request the OIDC token
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-deploy
          aws-region: ap-south-1
      - run: aws sts get-caller-identity
```
No access keys stored anywhere. The same pattern works for Azure and GCP.

## The built-in GITHUB_TOKEN
- Created automatically per run, expires when the job ends
- Scoped by `permissions:`
- Can comment on PRs, push to the repo, create releases and push to GHCR
- Can't trigger other workflows by default (to prevent loops); use a GitHub App token if you need that

## Hands-on
1. Add a secret and a variable, and print the variable (not the secret) in a workflow.
2. Add an environment secret on `production` with a required reviewer.
3. (AWS account needed) Set up the OIDC provider and role, then run `aws sts get-caller-identity` from a workflow.
4. Try changing the `sub` condition and see the assume-role fail.

## Check yourself
1. Why prefer OIDC over stored access keys?
2. Which `permissions:` line enables OIDC?
3. Which part of the trust policy stops other repos assuming the role?

<details><summary>Answers</summary>

1. Credentials are short-lived and nothing long-lived sits in GitHub.
2. `id-token: write`.
3. The `sub` (subject) condition.
</details>
