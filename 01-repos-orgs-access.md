# 01: Repos, Organizations and Access

## What GitHub is
GitHub hosts Git repos and adds collaboration (pull requests, issues), automation (Actions) and security tooling around them. Git is the tool; GitHub is the platform.

## Structure
```
Account / Organization
  └── Repository (public, private, internal)
        ├── Branches, tags, releases
        ├── Issues, Pull requests
        ├── Actions workflows, secrets, environments
        └── Settings (access, protection, security)
```
- **Personal account**: you.
- **Organization**: a company or team space that owns repos, with members, **teams** and central policies. DevOps work happens almost entirely in orgs.
- **Visibility**: public (everyone), private (invited people), internal (everyone in the enterprise).

## Repo basics
Every repo should have: `README.md`, `.gitignore`, `LICENSE` (if open source), `CODEOWNERS`, `.github/` (workflows, PR template).

**Fork** = your own copy of someone else's repo (used for contributing without write access). Inside a company you usually **clone and branch** instead.

## Permissions (least privilege)
| Role | Can |
|------|-----|
| Read | view, clone |
| Triage | manage issues/PRs |
| Write | push branches, merge PRs |
| Maintain | manage repo without destructive settings |
| Admin | everything, including settings and deletion |

- Give access to **teams**, not individuals
- Use **Write** for developers; keep **Admin** to a few people
- Humans leave; repos should not depend on one person

## Authentication (recap)
- **SSH key** or **HTTPS + personal access token** for your machine (Git module 15)
- Turn on **2FA**; org can require it
- Pipelines use the built-in **`GITHUB_TOKEN`** or OIDC, not your personal token
- **Deploy key**: read-only SSH key for one repo (for servers that pull code)
- **GitHub App**: a proper bot identity for integrations; better than a shared "bot user" with a PAT

## Org-level things worth knowing
- **Teams** and nested teams
- **Org secrets/variables** shared across repos
- **Rulesets / policies** applied to many repos
- **SSO (SAML)** and audit log (who did what)
- **Repo templates**: a starter repo that carries your standard files and workflows

## Hands-on
1. Create a private repo with README and `.gitignore`.
2. `git clone` it over SSH, commit, push.
3. Create a second team-style access: add a collaborator with **Read** access.
4. Mark it as a **template repository** in Settings.

## Check yourself
1. Fork or branch, when you have Write access?
2. Why give permissions to teams?
3. What should pipelines authenticate with, instead of your PAT?

<details><summary>Answers</summary>

1. Branch.
2. Easier to manage and audit; nothing breaks when a person leaves.
3. `GITHUB_TOKEN` or OIDC.
</details>
