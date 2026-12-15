# Changelog

This file records notable changes to the project.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.2] - 2026-12-15

### Changed

- Updated `clap`, `dirs`, `redis`, `serde`, `serde_json`, and `toml`, and pinned direct crate dependencies to exact versions.
- Switched automated Cargo and GitHub Actions dependency updates from Renovate to Dependabot.

### Fixed

- Fixed Homebrew formula publishing by passing the required workflow inputs and using the release tag as the formula version.

## [0.2.1] - 2026-09-04

### Changed

- Updated `clap`, `dotenvy`, `redis`, `serde`, `serde_json`, and `toml`.

## [0.2.0] - 2026-06-10

### Added

- Added automated publishing of a Homebrew formula for tagged releases.
- Documented how to install the CLI using Homebrew or prebuilt binaries from GitHub Releases.

### Changed

- Moved 32-bit Linux ARM release builds into Docker.
- Updated Rust dependencies, including `clap`, `redis`, and `toml`.

## [0.1.0] - 2026-04-14

This release points to the same commit as [0.0.3].

## [0.0.3] - 2026-04-14

### Added

- Added `--prefix` and `--suffix` flags for reading credentials from custom `.env` key names.

### Changed

- Included the selected prefix and suffix in Redis cache keys.

## [0.0.2] - 2026-04-10

### Added

- Added a Japanese README.

## [0.0.1] - 2026-04-10

### Added

- Added a CLI that reads AWS credentials from `.env` files and writes AWS CLI `credential_process` version 1 JSON.
- Added support for multiple credential key naming conventions and optional Redis caching with a configurable TTL.

[0.2.2]: https://github.com/sinofseven/aws-credential-process-provider-from-dotenv/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/sinofseven/aws-credential-process-provider-from-dotenv/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/sinofseven/aws-credential-process-provider-from-dotenv/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/sinofseven/aws-credential-process-provider-from-dotenv/releases/tag/v0.1.0
[0.0.3]: https://github.com/sinofseven/aws-credential-process-provider-from-dotenv/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/sinofseven/aws-credential-process-provider-from-dotenv/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/sinofseven/aws-credential-process-provider-from-dotenv/releases/tag/v0.0.1
