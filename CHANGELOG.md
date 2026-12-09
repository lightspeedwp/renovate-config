# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Every Renovate update automerges once all status checks are green, majors and 0.x included.
- `platformAutomerge` is off again: GitHub native auto-merge merges a PR on a repository without
  required checks before CI runs, which defeats the green-checks condition.

### Added

- Track the Spec Kit version (`speckit_version` in `.specify/init-options.json`) against
  `github/spec-kit` releases in every repository that has one. They automerge like every other
  update; the PR body says to run `specify integration upgrade` afterwards, because the version
  bump alone does not refresh the `.specify/` templates and skills.

### Changed

- Set `platformAutomerge: true` so Renovate uses the platform's native automerge (which still requires every branch-protection requirement, including review, to be satisfied) instead of relying on Renovate's own merge. Auto-merge policy (`automerge` for minor/patch non-0.x + digest/pin/lockfile) and `meta:no-changelog` are unchanged.

### Fixed

- Renovate now checks repositories daily (`* 0-3 * * *`, four-hour window) instead of only before 07:00 Monday. A weekly window left digest updates with an elapsed three-day cooldown still showing a pending `renovate/stability-days` check until the next Monday, which blocked automerge. Mend's Community job queue checks active repositories roughly every four hours, so the window must be at least that wide.
- Set `internalChecksFilter: "strict"` explicitly so Renovate does not create a branch or PR while its minimum-release-age check is pending. Updates with no release timestamp are held instead of being raised with a check that can never flip.
- Allow Docker digest and pinDigest updates without a release timestamp. Unversioned image tags such as `postgres` have no version timestamp to age against; with the default `timestamp-required` they stayed pending indefinitely. Versioned tags still use the three-day cooldown when the registry provides a timestamp.

- Keep the default `renovate/` branch prefix. The `deps/` prefix made `.github`'s `Validate branch name` check fail (it exempts only `renovate/` and `dependabot/`, and rejects dots such as `7.x`). `prHeader` already satisfies the PR template check.

- Renovate pull requests get `meta:no-changelog` by default. Repositories that override `labels` must retain `meta:no-changelog` for Renovate pull requests to pass the changelog gate in `.github` and `tas-plugin`. The inherited `prHeader` supplies the PR template's non-empty sections.
- Stop pinning npm devDependencies (`:pinDevDependencies` ignored): exact pins conflicted with `overrides` in `.github` (`EOVERRIDE`, failing every `npm ci`). Action and Docker digest pins stay.
- Ignore `**/archived/**` paths so archived workflows are not re-pinned.
- Disable updates to the Keep UI/API digests in `lightspeed-hosting-infra`: they are release-coupled and checked against `keep/versions.env`.
- Allow GHCR and Google Artifact Registry image updates without release timestamps while keeping the three-day cooldown for releases with timestamps.

- Semantic commit titles (`chore(deps):`), weekly schedule (before 07:00 Monday, Africa/Johannesburg), 3-day `minimumReleaseAge`, `prConcurrentLimit` 5, and one grouped pull request for non-major GitHub Actions updates.

### Changed

- Automerge only non-major updates: minor and patch (not 0.x) plus digest, pin and lock-file
  maintenance, through `packageRules` as the Renovate docs recommend. Major updates and 0.x versions
  stay open for a human. Replaces the top-level `automerge: true`.
- Stop excluding `lightspeed-hosting-infra` from automerge: it is now merged by Renovate once its
  status checks pass, like every other repository. Removes the `matchRepositories` exclusion rule.
- Clarify how repositories can override inherited automerge package rules.

### Added

- Organisation-wide inherited Renovate config: no onboarding PR, config file optional, and every
  update automerged by Renovate once status checks pass (`platformAutomerge` off).
