GH-Actions-Governance is an organization by [@rajbos](https://github.com/rajbos) that holds the tooling to govern the use of GitHub Actions in your own organization: get actions in through a reviewed request, keep them in an organization you control, make them easy to find, and keep them up to date safely. The repositories are:

|#|Description|Link|
|---|---|---|
|1|Request process for reviewing and approving actions before they can be used internally, including automated security checks|[github-actions-requests](https://github.com/gh-actions-governance/github-actions-requests)|
|2|Internal Marketplace for GitHub Actions, hosted on GitHub Pages in your own organization|[actions-marketplace](https://github.com/gh-actions-governance/actions-marketplace)|
|3|Keeps your forked actions up to date, with a review step before any upstream change is pulled in|[github-fork-updater](https://github.com/gh-actions-governance/github-fork-updater)|

Reach out to Rob on [Mastodon](https://mstdn.social/@Rob_Bos) or read more info on his blog [https://devopsjournal.io](https://devopsjournal.io).

## Why govern the actions you use?

Every action you call in a workflow is code from the internet that runs with access to your source code, secrets and tokens. Pointing at a tag such as `@v1` means the owner can change what runs in your pipelines at any time. The approach behind these repositories is:

1. **Fork** the actions you use into a dedicated actions organization that you control, and only allow actions from that organization (plus GitHub's own).
2. **Review** every new action before it is forked, with a manual review backed by automated security scans.
3. **Discover** the approved actions through an internal marketplace, so teams reuse what is already approved.
4. **Update** the forks deliberately: review the incoming upstream changes before pulling them in.

This is described as a set of maturity levels in [Maturity levels of using GitHub Actions securely](https://devopsjournal.io/blog/2021/12/11/GitHub-Actions-Maturity-Levels).

## How the repositories fit together

```
  user needs an action
          │
          ▼
┌───────────────────────────┐  issue + label   ┌──────────────────────────────┐
│ github-actions-requests   │ ───────────────▶ │ security checks (CodeQL,     │
│ "Request new action" issue│                  │ Dependabot, Trivy) → results │
└───────────────────────────┘ ◀─────────────── │ posted back on the issue     │
          │ approved                           └──────────────────────────────┘
          ▼
┌───────────────────────────┐
│ fork into your actions org│
└───────────────────────────┘
          │                         │
          ▼                         ▼
┌───────────────────────────┐   ┌───────────────────────────┐
│ actions-marketplace       │   │ github-fork-updater       │
│ lists all actions in the  │   │ opens an issue when an    │
│ org on a GitHub Pages site│   │ upstream changed; label   │
│ so teams can find them    │   │ `update-fork` to pull in  │
└───────────────────────────┘   └───────────────────────────┘
```

## Getting started

All three repositories are meant to be **forked into the organization that hosts your actions** and configured there. Each repository's README has the full setup; the short version:

### 1. Request and review actions: [github-actions-requests](https://github.com/gh-actions-governance/github-actions-requests)
- Users open a **Request new action** issue with the action (`owner/repo`), the reason and the intended usage.
- The review team is notified, reviews the request manually, and labels the issue `security-check`.
- Workflows then fork the action into a test organization, enable CodeQL and Dependabot on it, run a Trivy scan for container based actions, and post the results back on the issue.
- After sign-off, the action is forked into your actions organization and is ready for use.
- Needs a `GH_TOKEN` secret with enough access to fork repositories into the target organization.
- Background: [Setup an internal GitHub Actions Marketplace](https://devopsjournal.io/blog/2021/10/14/GitHub-Actions-Internal-Marketplace) and the [video walkthrough](https://youtu.be/hYvFrlzeU8o).

### 2. Find approved actions: [actions-marketplace](https://github.com/gh-actions-governance/actions-marketplace)
- Fork it into your actions organization and enable the `get-action-data` workflow.
- In **Settings → Pages**, set the source to **GitHub Actions**.
- On a schedule (weekdays) it scans every repository in the organization for an `action.yml`, writes `actions-data.json` to the `gh-pages` branch, and publishes a searchable marketplace site at `https://<org>.github.io/actions-marketplace/`.
- Background: [Setup an internal GitHub Actions Marketplace](https://devopsjournal.io/blog/2021/10/14/GitHub-Actions-Internal-Marketplace).

### 3. Keep forks up to date: [github-fork-updater](https://github.com/gh-actions-governance/github-fork-updater)
- Fork it into your actions organization, enable issues on the fork, and enable the `check-workflow.yml` workflow.
- Configure a GitHub App (recommended: `GH_AUTOMATION_ID`, `GH_AUTOMATION_PRIVATE_KEY` and variable `USE_GITHUB_APP=true`) or a `PAT_GITHUB` secret.
- On a schedule (weekdays) it checks every fork in the organization for upstream changes and opens an issue with a link to review them.
- After reviewing the changes, add the `update-fork` label to the issue: the default branch and all tags are updated and the issue is closed.
- Background: [GitHub Actions & Security: Best practices - Forking Action repositories](https://devopsjournal.io/blog/2021/02/06/GitHub-Actions-Forking-Repositories), [GitHub Access Tokens explained](https://devopsjournal.io/blog/2022/01/03/GitHub-Tokens) and the [demo video](https://youtu.be/Jj033ffS1YQ).

### Recommended organization settings
- In your organization's **Settings → Actions → General**, allow only actions from your own actions organization (and, if you want, actions created by GitHub).
- Pin actions to a full commit SHA in your workflows, not to a tag or branch.
- Give teams a separate test organization to try out actions before they are requested, so the review process does not block experimenting.

## Further reading
- [Setup an internal GitHub Actions Marketplace](https://devopsjournal.io/blog/2021/10/14/GitHub-Actions-Internal-Marketplace)
- [GitHub Actions & Security: Best practices - Forking Action repositories](https://devopsjournal.io/blog/2021/02/06/GitHub-Actions-Forking-Repositories)
- [Maturity levels of using GitHub Actions securely](https://devopsjournal.io/blog/2021/12/11/GitHub-Actions-Maturity-Levels)
- [GitHub Access Tokens explained](https://devopsjournal.io/blog/2022/01/03/GitHub-Tokens)

Actions that Rob maintains himself live in the [devops-actions](https://github.com/devops-actions) organization.
