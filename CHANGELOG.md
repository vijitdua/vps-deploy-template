# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.0.4] - 2026-05-23

### Added

- `releases` and `develop` branches; GitHub default branch is `releases`
- [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), issue and PR templates
- [CHANGELOG.md](CHANGELOG.md) and GitHub Releases for all versions
- README refresh with project page link and branch model

## [0.0.3] - 2026-04-04

### Fixed

- Cloudflare tunnel ingress routes to `http://${PROJECT}-app:${APP_PORT}` instead of service name `app` (avoids ambiguity when multiple stacks share an external Docker network)

## [0.0.2] - 2026-04-04

### Changed

- Deploy workflow: central **Resolve deploy configuration** step with required-field validation
- Safer multiline `GITHUB_ENV` handling for SSH private key and `ENV_FILE` secret
- Env naming refactored to `*_VAL` pattern at workflow top level

## [0.0.1] - 2026-03-30

### Added

- Initial template: MIT license, root README, example `Dockerfile` and `docker-compose.yml`
- GitHub Actions deploy workflow ([`vps-deploy-template/.github/workflows/deploy.yml`](vps-deploy-template/.github/workflows/deploy.yml))
- [GitHub Actions setup guide](vps-deploy-template/.github/README.md) (variables and secrets reference)
