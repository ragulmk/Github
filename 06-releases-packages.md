# 06: Releases and Packages

## Releases
A **release** is a tag plus notes and downloadable files (binaries, zips).
```bash
git tag -a v1.2.0 -m "Release 1.2.0" && git push origin v1.2.0
gh release create v1.2.0 --generate-notes ./dist/app.zip
```
- Follow **semantic versioning** (`MAJOR.MINOR.PATCH`)
- `--generate-notes` builds a changelog from merged PRs
- Mark pre-releases with `--prerelease`

### Release on tag push
```yaml
on:
  push:
    tags: ["v*"]

permissions:
  contents: write              # needed to create the release

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./build.sh
      - run: gh release create "$GITHUB_REF_NAME" dist/* --generate-notes
        env:
          GH_TOKEN: ${{ github.token }}
```

## Packages and GHCR (container images)
**GitHub Container Registry** (`ghcr.io`) stores Docker images next to your code. Auth uses `GITHUB_TOKEN`, with no extra account.

```yaml
permissions:
  contents: read
  packages: write

jobs:
  image:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest
```
Pull anywhere:
```bash
docker pull ghcr.io/my-org/my-app:<sha>
```

### Image tagging tips
- Tag by **commit SHA** (immutable, traceable) and deploy that, not `latest`
- Also tag release versions (`v1.2.0`)
- Package visibility and access are set per package; link it to the repo

Other registries: GitHub Packages also supports npm, Maven, NuGet and RubyGems.

## Versioning and deployment flow (typical)
```
PR merged -> CI builds image :sha -> deploy to staging -> approval -> deploy same :sha to prod
Tag v1.2.0 -> release created, image also tagged v1.2.0
```
Promote the **same artifact** through environments; do not rebuild per environment.

## Hands-on
1. Create a release manually with `gh release create`.
2. Add the tag-triggered release workflow and push `v0.1.0`.
3. Build and push a small Docker image to GHCR from Actions (after the Docker module, if you want to wait).
4. Pull it locally with `docker pull`.

## Check yourself
1. Why tag images with the commit SHA?
2. What permission does pushing to GHCR need?
3. Why promote one artifact across environments?

<details><summary>Answers</summary>

1. It's immutable and traces back to the exact code.
2. `packages: write`.
3. What you tested in staging is exactly what runs in prod.
</details>
