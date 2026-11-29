GH-Actions-Governance is an organization by [@rajbos](https://github.com/rajbos) that holds the tooling to govern the use of GitHub Actions in your own organization: get actions in through a reviewed request, keep them in an organization you control, make them easy to find, and keep them up to date safely. The repositories are:

|#|Description|Link|
|---|---|---|
|1|Request process for reviewing and approving actions before they can be used internally, including automated security checks|[github-actions-requests](https://github.com/gh-actions-governance/github-actions-requests)|
|2|Internal Marketplace for GitHub Actions, hosted on GitHub Pages in your own organization|[actions-marketplace](https://github.com/gh-actions-governance/actions-marketplace)|
|3|Keeps your forked actions up to date, with a review step before any upstream change is pulled in|[github-fork-updater](https://github.com/gh-actions-governance/github-fork-updater)|

Reach out to Rob on [Mastodon](https://mstdn.social/@Rob_Bos) or read more info on his blog [https://devopsjournal.io](https://devopsjournal.io).

## Why govern the actions you use?

An action runs code in your workflow and may have access to your source code, secrets and tokens. Pointing at a tag such as `@v1` means the owner can change what runs in your pipelines. The approach behind these repositories is:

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
          │ approved + final signoff           └──────────────────────────────┘
          ▼
┌───────────────────────────┐
│ fork into your actions org│
└───────────────────────────┘
          │                         │
          ▼                         ▼
┌───────────────────────────┐   ┌───────────────────────────┐
│ actions-marketplace       │   │ github-fork-updater       │
│ catalogs discovered       │   │ opens an issue when an    │
│ actions and workflows     │   │ upstream changed; label   │
│ on a GitHub Pages site    │   │ `update-fork` to pull in  │
└───────────────────────────┘   └───────────────────────────┘
```

The tools coordinate through the action repositories in your organization, not through a direct integration between the marketplace and the updater. The marketplace is a catalog of what it discovers, not an approval or policy-enforcement mechanism.

## Getting started

Fork and configure the tools for your own organizations. The marketplace and fork updater operate on the organization that owns their repository; the request workflows also use separate configured destinations for test and approved forks. Each repository's README has more setup details; inspect and adapt the workflows before enabling them.

### 1. Request and review actions: [github-actions-requests](https://github.com/gh-actions-governance/github-actions-requests)
- Users open a **Request new action** issue with the action (`owner/repo`), the reason and the intended usage.
- The review team is notified, reviews the request manually, and labels the issue `security-check`.
- The security workflow is designed to fork the action into a test organization, enable Dependabot alerts, run CodeQL and check container-based actions with Trivy. Results are reported on the issue; Dependabot results are retrieved separately using the `load-dependabot-alerts` label.
- After review, the `final-signoff` label triggers a workflow intended to fork the action into the approved actions organization.
- Configure `GH_TOKEN` with the required access, and update the hard-coded test and destination organizations and upstream action/workflow references before use. Review the workflows in your own environment rather than assuming the scans or signoff have succeeded.
- Background: [Setup an internal GitHub Actions Marketplace](https://devopsjournal.io/blog/2021/10/14/GitHub-Actions-Internal-Marketplace) and the [video walkthrough](https://youtu.be/hYvFrlzeU8o).

### 2. Discover actions: [actions-marketplace](https://github.com/gh-actions-governance/actions-marketplace)
- Fork it into your actions organization and enable the `get-action-data` workflow.
- In **Settings → Pages**, set the source to **GitHub Actions**.
- The `get-action-data` workflow uses [load-available-actions](https://github.com/devops-actions/load-available-actions) to catalog actions and reusable workflows, and writes `actions-data.json` to `gh-pages`. Its scheduled run is weekdays at 00:07 UTC; repository access depends on the token provided as `PAT`.
- Static files are synced by `sync-to-gh-pages.yml`; the Pages deployment runs after that workflow succeeds or when manually dispatched. A data update alone does not trigger that deployment workflow, so verify your deployment after updating the catalog.
- Background: [Setup an internal GitHub Actions Marketplace](https://devopsjournal.io/blog/2021/10/14/GitHub-Actions-Internal-Marketplace).

### 3. Keep forks up to date: [github-fork-updater](https://github.com/gh-actions-governance/github-fork-updater)
- Fork it into your actions organization, enable issues on the fork, and enable the `check-workflow.yml` workflow.
- Configure a GitHub App (recommended: `GH_AUTOMATION_ID`, `GH_AUTOMATION_PRIVATE_KEY` and variable `USE_GITHUB_APP=true`) or a `PAT_GITHUB` secret.
- On a schedule (weekdays at 00:07 UTC) it checks forks in the organization for upstream changes and opens an issue with a link to review them.
- After reviewing the changes, add the `update-fork` label to trigger the update workflow. It attempts to update the upstream default branch and tags and close the issue; check the workflow result and handle any conflicts.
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
