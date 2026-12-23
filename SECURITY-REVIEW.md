# Security review: workflows and supply chain

This repository publishes the `ghcr.io/g-core/fastedge-mcp-server` image (and its base image)
that every plugin user pulls, and syncs reference docs from fastedge-plugin with a GitHub App
token. A defect in `.github/**` can publish an image nobody reviewed.

Check every change to `.github/**`, the Dockerfiles or the lock file against the classes
below. `workflow-lint.yaml` checks the classes marked *(linted)* on every pull request; the
rest need a reader.

- **C1 PR code on trusted runners or near secrets** *(linted)*. This repository is
  public: no job runs on a self-hosted runner. `pull_request_target` or `workflow_run`
  that checks out PR code while secrets are available is a finding.
- **C2 Secrets handed to movable code** *(linted)*. Every action outside this repository
  is pinned to a full commit SHA (Dependabot keeps the pins current), above all one that
  receives a write token or the App credentials. Base images are pinned by digest.
- **C3 Floating tools where secrets or publishing are** *(partly linted)*. Release jobs
  install only exact versions: Node and pnpm are pinned, no `curl | sh`, no `dlx` or
  `@latest`. The lock file is committed and installs are frozen (`pnpm --frozen-lockfile`).
- **C4 Untrusted text in scripts** *(linted)*. Tag names, dispatch payloads, workflow
  inputs and step outputs are never interpolated into a `run:` script with `${{ }}`; pass
  them through `env:` and validate them before use.
- **C5 Poisoned caches** *(partly linted)*. Release jobs restore no package-manager cache.
- **C6 Secrets in the repository.** No credential in committed files or history. The App
  credentials live only in the `release` (required reviewers; `main` and `v*` tags) and
  `main-only` environments. A secret no workflow reads is deleted.
- **C7 Over-broad tokens** *(partly linted)*. `permissions:` are the least each workflow
  or job needs; App tokens name their repositories and permissions; checkouts set
  `persist-credentials: false`. No workflow uses Vault: secrets come from GitHub environments.
- **C8 Runner and repository settings** *(not lintable)*. Self-hosted runner groups must
  not accept public repositories. Checked in the organisation settings, not in this tree.

The server image is published only from a `v*` tag, after the token-broker isolation gate
passes. The base image is published by a manual run from `main` with the job token alone (no
environment, no App credentials, no gate); each version is published once and never moved.
