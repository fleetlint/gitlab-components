# Changelog

All notable changes to the component are documented here.
Format: Keep a Changelog. Versioning: Semantic Versioning, independent of fleetlint's.

## [Unreleased]

## [0.4.0] - 2027-01-01

### Changed

- Installs fleetlint v0.13.1 by default (0.3.0 installed v0.12.0), with catalog 0.10.0. Rules that read source code also read Elixir and Terraform files, so a repository with such files may report more; the environments of a Hugo site no longer count as subprojects. Set `version` to stay on an older release.

## [0.3.0] - 2026-12-31

### Changed

- Installs fleetlint v0.12.0 by default (0.2.0 installed v0.11.0). Since then Terraform, Helm, Ansible, Swift and Elixir are stacks, and `fix` writes task runner files with working commands. A tier, stack list, task runner or rule override set for a directory both under `scopes:` and in its nested file is a configuration error, as are settings a scope never read; subprojects two directories down are checked, so a repository without `scopes:` may report more. Set `version` to stay on an older release.

### Fixed

- Code Quality entries of a finding in a subproject name its file from the project's root, and so do those of a run with `path` set to a directory inside the repository, with fleetlint v0.12.0 and newer too. Before, they pointed to files that do not exist, and the same finding in two subprojects had one fingerprint.

## [0.2.0] - 2026-11-15

### Changed

- Installs fleetlint v0.11.0 by default (0.1.0 installed v0.9.0). Since then `init` writes the detected stacks and published artifacts into `.fleetlint.yaml`, so the onboarding merge request shows what is checked (0.10.0); `exceptions: false` also forbids disabling a rule, so a configuration that disabled a security rule of `fleetlint:strict` no longer loads, and usage errors exit 2 instead of 3 (0.11.0). Set `version` to stay on an older release.

## [0.1.0] - 2026-10-24

The first release. It installs fleetlint v0.9.0 by default.

### Added

- The component `fleetlint`: checks the project with every finding in the Code Quality widget, keeps `fleetlint.json`, and fails at `fail-on`.
- `pr: true`: a pipeline of the default branch opens the onboarding merge request, or the fixes merge request, with `FLEETLINT_TOKEN` (needs fleetlint 0.9.0 or newer).
- The release is installed with its checksum and cosign signature verified (`verify`), in an Alpine image of choice (`image`).
