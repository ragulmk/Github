# 03: GitHub Actions, the Basics

GitHub Actions is GitHub's built-in CI/CD. A YAML file in your repo says: **when X happens, run these steps on a machine.**

## Vocabulary
| Term | Meaning |
|------|---------|
| **Workflow** | A YAML file in `.github/workflows/` |
| **Event / trigger** | What starts it (`push`, `pull_request`, `schedule`, `workflow_dispatch`...) |
| **Job** | A group of steps that runs on one runner. Jobs run in parallel by default |
| **Step** | One command (`run:`) or one reusable action (`uses:`) |
| **Runner** | The machine: GitHub-hosted (`ubuntu-latest`) or self-hosted |
| **Action** | A reusable step, e.g. `actions/checkout` |

```
Event -> Workflow -> Job(s) -> Step(s) on a Runner
```

## Your first workflow
`.github/workflows/ci.yml`
```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read            # least privilege for GITHUB_TOKEN

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4          # get the code
      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm test
```
Commit and push: the run appears in the repo's **Actions** tab. Make the `test` job a **required status check** in branch protection (Module 02).

## Triggers you will use
```yaml
on:
  push:
    branches: [main]
    paths: ["src/**"]          # only when these files change
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 2 * * *"        # daily 02:00 UTC
  workflow_dispatch:           # manual "Run workflow" button
  release:
    types: [published]
```

## Context, variables and outputs
```yaml
steps:
  - run: echo "Branch is ${{ github.ref_name }}, commit ${{ github.sha }}"
  - run: echo "Actor is ${{ github.actor }}"
env:
  APP_ENV: ci
```
Useful: `github.repository`, `github.event_name`, `runner.os`.

Pass data between steps:
```yaml
- id: ver
  run: echo "version=1.2.3" >> "$GITHUB_OUTPUT"
- run: echo "Using ${{ steps.ver.outputs.version }}"
```
Pass data between jobs with `outputs:` on the job and `needs.<job>.outputs.<name>`.

## Job dependencies and conditions
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps: [...]
  deploy:
    needs: build                              # wait for build
    if: github.ref == 'refs/heads/main'       # only on main
    runs-on: ubuntu-latest
    steps: [...]
```

## Debugging
- Read the step log; expand the failing step
- **Re-run failed jobs** from the UI
- Enable debug logging: set repo secret/variable `ACTIONS_STEP_DEBUG=true`
- `gh run list`, `gh run view <id> --log-failed`
- Test locally with `act` (approximation only)

## Hands-on
1. Add `ci.yml` to a repo with any simple test or just `echo` steps.
2. Open a PR and watch the check appear.
3. Add a `workflow_dispatch` trigger and run it manually.
4. Make the job a required check.

## Check yourself
1. Do jobs run in parallel or in sequence by default?
2. How do you make job B wait for job A?
3. Why set `permissions:` explicitly?

<details><summary>Answers</summary>

1. In parallel.
2. `needs: A`.
3. To give the token only the access it needs (least privilege).
</details>
