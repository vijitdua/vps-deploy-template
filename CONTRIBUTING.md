# Contributing to VPS Deploy Template

Official project: **[vijitdua.com/projects/vps-deploy-template](https://vijitdua.com/projects/vps-deploy-template)** · Author: **[vijitdua.com](https://vijitdua.com)**

Thank you for your interest in contributing.

Canonical policy (templates, expectations, when to use GitHub):

- [Contributing · Open Source](https://vijitdua.com/open-source/contributing)
- [Issue template (copy/paste)](https://vijitdua.com/open-source/contributing?template=issue)
- [PR template (copy/paste)](https://vijitdua.com/open-source/contributing?template=pr)

## TL;DR

- This project is listed on [/open-source](https://vijitdua.com/open-source).
- **Bug or feature for the repo?** Open a GitHub issue (or PR). Use the templates here or on the site.
- **Security issue?** [Security policy](https://vijitdua.com/open-source/security). Serious issues: contact privately before posting details publicly.
- Keep PRs small. Prefer branch/title like `42-short-name` when an issue exists.
- Read [LICENSE](LICENSE). Major work may appear on [/contributions](https://vijitdua.com/contributions) at my discretion.

## This repository

| Branch | Purpose |
|--------|---------|
| `develop` | Integration — **open PRs here** |
| `releases` | Production line — merge from `develop` |

1. Fork, branch from `develop`.
2. One logical change per PR.
3. Copy the `vps-deploy-template/` folder into your app repo when testing workflow changes end-to-end.

## Reporting bugs

Include reproduction steps when you can. For workflow issues, paste a **GitHub Actions run URL** and relevant log excerpts in the issue.

See [docs in README](README.md) and the [GitHub Actions setup guide](vps-deploy-template/.github/README.md).

## Local development

1. Clone and check out `develop`.
2. Copy `vps-deploy-template/` contents into a test app repository root.
3. Configure Variables and Secrets per [`.github/README.md`](vps-deploy-template/.github/README.md).
4. Push to your app repo’s deploy branch (default in the workflow: `production`) to exercise the pipeline.

## Expectations

I maintain open source in my spare time. I may not respond to non-critical issues or PRs immediately — thank you for your patience.

If you care how you are credited on [vijitdua.com/contributions](https://vijitdua.com/contributions) for significant work, add links in the PR **Credit** section; otherwise I use your GitHub username.
