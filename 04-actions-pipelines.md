# 04: Actions, Real Pipelines

## 1. Caching dependencies (speed)
```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: npm               # built-in cache for npm/pip/maven/gradle
```
Generic cache:
```yaml
- uses: actions/cache@v4
  with:
    path: ~/.cache/pip
    key: pip-${{ hashFiles('requirements.txt') }}
```

## 2. Artifacts (pass files between jobs / keep outputs)
```yaml
- uses: actions/upload-artifact@v4
  with: { name: build, path: dist/ }
# in another job:
- uses: actions/download-artifact@v4
  with: { name: build }
```

## 3. Matrix (test many versions in parallel)
```yaml
strategy:
  fail-fast: false
  matrix:
    node: [18, 20, 22]
    os: [ubuntu-latest, windows-latest]
runs-on: ${{ matrix.os }}
steps:
  - uses: actions/setup-node@v4
    with: { node-version: "${{ matrix.node }}" }
```

## 4. Concurrency (avoid duplicate/overlapping runs)
```yaml
concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: true      # for CI; use false for deployments
```

## 5. Reusable workflows (write once, call everywhere)
`.github/workflows/build.yml` in a shared repo:
```yaml
on:
  workflow_call:
    inputs:
      node-version: { type: string, default: "20" }
    secrets:
      NPM_TOKEN: { required: false }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
```
Caller:
```yaml
jobs:
  call-build:
    uses: my-org/shared-workflows/.github/workflows/build.yml@main
    with: { node-version: "22" }
    secrets: inherit
```
Also exists: **composite actions** (bundle several steps into one action).

## 6. Environments and approvals (safe deploys)
**Environments** (`dev`, `staging`, `prod`) are configured in repo Settings and can have:
- **Required reviewers** (manual approval before the job runs)
- **Wait timer**, branch restrictions (only `main` can deploy to prod)
- Their **own secrets and variables**

```yaml
jobs:
  deploy-prod:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production         # pauses here until approved
    steps:
      - run: ./deploy.sh
```

## 7. A complete CI -> CD pipeline
```yaml
name: pipeline
on:
  push: { branches: [main] }
  pull_request:

permissions: { contents: read }

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm test
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with: { name: dist, path: dist/ }

  deploy-staging:
    if: github.ref == 'refs/heads/main'
    needs: test
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/download-artifact@v4
        with: { name: dist }
      - run: echo "deploy to staging"

  deploy-prod:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production        # needs approval
    steps:
      - uses: actions/download-artifact@v4
        with: { name: dist }
      - run: echo "deploy to prod"
```
Flow: PRs run tests only. Merge to `main` deploys to staging, then waits for a human to approve prod.

## 8. Runners
| | GitHub-hosted | Self-hosted |
|---|---------------|-------------|
| Setup | none | you install and maintain |
| Clean machine each job | yes | no (unless ephemeral) |
| Access to private network | no | yes |
| Cost | minutes quota | your infra |

Use self-hosted when you need private network access, special hardware or lower cost at scale. Prefer **ephemeral** runners. Never use self-hosted runners on public repos (anyone's PR code could run on your machine).

## 9. Tips
- Keep workflows short; move logic into scripts (`./scripts/test.sh`) you can run locally
- Fail fast with clear step names
- `timeout-minutes:` on jobs to avoid stuck builds
- Use `if: failure()` / `if: always()` for notifications and cleanup
- Put infra changes behind a PR plan + approved apply (Terraform later)

## Hands-on
1. Add caching and a matrix to your CI.
2. Create `staging` and `production` environments; add yourself as required reviewer for production.
3. Build the complete pipeline above and watch it pause for approval.
4. Move your build into a reusable workflow and call it from a second repo.

## Check yourself
1. What does `environment: production` give you?
2. Why avoid self-hosted runners on public repos?
3. When use `cancel-in-progress: true`?

<details><summary>Answers</summary>

1. Approval gates, branch restrictions and environment-scoped secrets.
2. Untrusted PR code could execute on your machine and network.
3. For CI on pushes and PRs (old runs are useless). Avoid it for deployments.
</details>
