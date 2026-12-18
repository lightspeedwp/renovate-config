# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Bump the `validate` workflow's Renovate pin from 45.38.0 to 45.41.4, the version the Mend-hosted
  app is running, so CI validates the config against the engine that applies it.
- Validate `org-inherited-config.json` against Renovate 45.38.0; the `validate` workflow pin
  moves from 44.257.9 to 45.38.0. Both versions accept the current config, so this
  only keeps CI on the current schema.
- Every Renovate update automerges once all status checks are green, majors and 0.x included,
  through `packageRules`, in every repository including `lightspeed-hosting-infra`. Exceptions:
  Spec Kit bumps (below) and the disabled Keep digests in `lightspeed-hosting-infra`.
- Clarify how repositories can override inherited automerge package rules.
- `platformAutomerge` is off again (it was switched on in #10): GitHub native auto-merge merges a
  PR on a repository without required checks before CI runs, which defeats the green-checks
  condition.

### Added

- Organisation-wide inherited Renovate config: no onboarding PR and config file optional.
- Track the Spec Kit version (`speckit_version` in `.specify/init-options.json`) against
  `github/spec-kit` releases in every repository that has one. These are the one exception to
  automerge: the PR body says to run `specify integration upgrade` on the branch before merging,
  because the version bump alone does not refresh the `.specify/` templates and skills.

### Fixed

- Disable Renovate lookups of `wpackagist-theme/lsx` org-wide: the package has no Packagist
  metadata, so every repository that requires it logged a `no-result` lookup failure. The theme is
  pinned and updated by hand.
- Renovate now checks repositories daily (`* 0-3 * * *`, four-hour window) instead of only before 07:00 Monday. A weekly window left digest updates with an elapsed three-day cooldown still showing a pending `renovate/stability-days` check until the next Monday, which blocked automerge. Mend's Community job queue checks active repositories roughly every four hours, so the window must be at least that wide.
- Set `internalChecksFilter: "strict"` explicitly so Renovate does not create a branch or PR while its minimum-release-age check is pending. Updates with no release timestamp are held instead of being raised with a check that can never flip.
- Allow Docker digest and pinDigest updates without a release timestamp. Unversioned image tags such as `postgres` have no version timestamp to age against; with the default `timestamp-required` they stayed pending indefinitely. Versioned tags still use the three-day cooldown when the registry provides a timestamp.

- Keep the default `renovate/` branch prefix. The `deps/` prefix made `.github`'s `Validate branch name` check fail (it exempts only `renovate/` and `dependabot/`, and rejects dots such as `7.x`). `prHeader` already satisfies the PR template check.

- Renovate pull requests get `meta:no-changelog` by default. Repositories that override `labels` must retain `meta:no-changelog` for Renovate pull requests to pass the changelog gate in `.github` and `tas-plugin`. The inherited `prHeader` supplies the PR template's non-empty sections.
- Stop pinning npm devDependencies (`:pinDevDependencies` ignored): exact pins conflicted with `overrides` in `.github` (`EOVERRIDE`, failing every `npm ci`). Action and Docker digest pins stay.
- Ignore `**/archived/**` paths so archived workflows are not re-pinned.
- Disable updates to the Keep UI/API digests in `lightspeed-hosting-infra`: they are release-coupled and checked against `keep/versions.env`.
- Allow GHCR and Google Artifact Registry image updates without release timestamps while keeping the three-day cooldown for releases with timestamps.

- Semantic commit titles (`chore(deps):`), Africa/Johannesburg timezone, 3-day `minimumReleaseAge`, `prConcurrentLimit` 5, and one grouped pull request for non-major GitHub Actions updates.
