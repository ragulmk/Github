# 02: Pull Requests and Branch Protection

## Pull request (PR) flow
```bash
git switch -c feature/add-health-check
# edit, commit
git push -u origin feature/add-health-check
gh pr create --fill          # or use the GitHub web UI
```
A PR proposes merging your branch into `main`, with discussion, automated checks and review.

### A good PR
- Small, one purpose
- Description: **why**, what changed, how tested, rollback plan
- Links the issue: `Closes #42` (auto-closes it on merge)
- Draft PR for early feedback
- Template at `.github/pull_request_template.md`

### Review
Reviewers can **comment**, **approve** or **request changes**. Reviewing means checking logic, tests, security, config and infra impact (for DevOps: IAM, ports, cost, blast radius).

## Merge methods
| Method | Result | Use when |
|--------|--------|----------|
| Merge commit | keeps all commits + merge commit | you want full history |
| Squash and merge | one commit per PR | most teams: clean `main` |
| Rebase and merge | linear, commits replayed | linear history, tidy commits |

Pick one default for the repo (Settings > General), and enable **"Automatically delete head branches"**.

## Protect main (the most important setting)
Use **Branch protection rules** or the newer **Rulesets** (applicable across many repos). Minimum set:
- Require a pull request before merging
- Require **1+ approvals** (2 for critical repos); dismiss stale approvals on new pushes
- Require **status checks to pass** (your CI jobs by name), and branch up to date
- Require **conversation resolution**
- Block **force pushes** and **deletion**
- Apply to admins too ("do not allow bypass") for important repos
- Optional: require signed commits, linear history, merge queue

## CODEOWNERS
`.github/CODEOWNERS` automatically requests review from owners of changed paths.
```
# last match wins
*                       @org/devs
/terraform/             @org/platform-team
/.github/workflows/     @org/devops
*.sql                   @org/dba
```
Turn on "Require review from Code Owners" in the protection rule. Protect workflow and infra paths this way.

## Issues and Projects (just enough)
- **Issue** = a tracked task/bug. Labels, assignees, milestones.
- **Issue forms/templates** in `.github/ISSUE_TEMPLATE/`
- **Projects** = a board/table over issues and PRs. Optional.
- Close issues from PRs with `Closes #N`.

## Hands-on
1. Enable protection on `main`: require PR, 1 approval, block force-push.
2. Add `CODEOWNERS` and a PR template.
3. Open a PR, get it approved by a second account or teammate, squash-merge it.
4. Try to push directly to `main` and read the rejection.

## Check yourself
1. Why require status checks?
2. What does CODEOWNERS do?
3. Which merge method gives one commit per PR?

<details><summary>Answers</summary>

1. Broken code can't merge until CI is green.
2. Auto-requests (and can require) review from the owners of changed paths.
3. Squash and merge.
</details>
