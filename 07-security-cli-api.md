# 07: Security, `gh` CLI and API

## Part 1: Security essentials

### Turn these on (Settings > Code security)
| Feature | What it does |
|---------|--------------|
| **Dependabot alerts** | warns about vulnerable dependencies |
| **Dependabot security/version updates** | opens PRs to fix or update them |
| **Secret scanning + push protection** | detects and blocks committed secrets |
| **Code scanning (CodeQL)** | finds vulnerabilities in your code |
| **Private vulnerability reporting** | lets researchers report issues privately |

Dependabot version updates, `.github/dependabot.yml`:
```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule: { interval: weekly }
  - package-ecosystem: github-actions     # keeps your actions updated
    directory: /
    schedule: { interval: weekly }
```

### Securing workflows (the DevOps part)
1. **Least-privilege token**: set `permissions: contents: read` at the top, and raise per job only if needed
2. **Pin third-party actions to a full commit SHA**, not a tag
   ```yaml
   - uses: some/action@a1b2c3d4e5f6...   # v2.1.0
   ```
   Tags can be moved; SHAs cannot. First-party `actions/*` are lower risk.
3. **Never** run untrusted code with secrets: avoid `pull_request_target` unless you know exactly why
4. **Script injection**: don't put untrusted values directly in `run:`
   ```yaml
   # BAD
   - run: echo "${{ github.event.pull_request.title }}"
   # GOOD
   - run: echo "$TITLE"
     env:
       TITLE: ${{ github.event.pull_request.title }}
   ```
5. Use **OIDC** instead of stored cloud keys (Module 05)
6. Protect `.github/workflows/` with CODEOWNERS
7. Self-hosted runners: ephemeral, never on public repos
8. Review **third-party actions** before using them

### Account and org security
- Require **2FA** and SSO for the org
- Review **audit log** and installed apps/tokens regularly
- Prefer fine-grained tokens with expiry

## Part 2: The `gh` CLI
```bash
gh auth login                       # authenticate
gh repo create my-org/app --private --clone
gh repo clone my-org/app
gh pr create --fill                 # open a PR from current branch
gh pr list; gh pr view 12; gh pr checks 12
gh pr merge 12 --squash --delete-branch
gh issue create --title "Bug" --body "Details"
gh run list                         # workflow runs
gh run view <id> --log-failed
gh run rerun <id> --failed
gh workflow run deploy.yml -f env=staging     # trigger workflow_dispatch
gh release create v1.0.0 --generate-notes
gh secret set NAME --body "value"
```
In workflows `gh` is preinstalled; give it `GH_TOKEN: ${{ github.token }}`.

## Part 3: REST/GraphQL API (when `gh` isn't enough)
```bash
gh api repos/my-org/app/branches/main/protection
gh api repos/my-org/app/pulls --jq '.[].title'
gh api -X POST repos/my-org/app/issues -f title="Automated issue" -f body="from script"
gh api graphql -f query='{ viewer { login } }'
```
Used for audits (list repos missing branch protection), bulk changes, and bots.

## Part 4: Webhooks and automation, briefly
- **Webhooks** push events (push, PR, release) to your URL: Jenkins, ArgoCD, chatops
- **GitHub Apps** are the recommended identity for integrations
- **Repository dispatch / workflow_dispatch** trigger workflows from outside

## Hands-on
1. Enable Dependabot, secret scanning, push protection and CodeQL on a repo.
2. Add `dependabot.yml` for your ecosystem plus `github-actions`.
3. Fix the "BAD" injection example in a workflow of your own.
4. Use `gh` to create a PR, check CI and merge it entirely from the terminal.
5. Use `gh api` to list branch protection settings for your repos.

## Check yourself
1. Why pin actions to a SHA?
2. Why is `run: echo "${{ github.event.issue.title }}"` dangerous?
3. What does push protection do?

<details><summary>Answers</summary>

1. Tags can be moved to malicious code; a SHA can't.
2. An attacker can craft a title that runs arbitrary shell commands (injection). Pass it through `env:`.
3. Blocks a push that contains a detected secret.
</details>

## You're done: what a DevOps engineer should now be able to do
- [ ] Organize repos, teams and least-privilege access
- [ ] Enforce PR review, CODEOWNERS and branch protection
- [ ] Write CI/CD in Actions with caching, matrix, environments and approvals
- [ ] Deploy to cloud with OIDC instead of stored keys
- [ ] Publish releases and images to GHCR
- [ ] Secure repos and workflows, and automate with `gh`
