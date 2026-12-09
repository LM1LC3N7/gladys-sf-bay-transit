# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Trademark notice in the README, the docs and THIRD_PARTY_NOTICES.md

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-27

### Added

- The next and following departure, the departures within 60 minutes, the
  service alerts in effect and the first alert at up to five stops of the San
  Francisco Bay Area, data provided by 511.org (your own free 511 token).
- The quota of the token kept (alerts too: their attempt and back-off survive a restart): intervals planned within 90 % of the hourly
  limit, every request counted (also across a restart), 429 and 5xx pauses.

[Unreleased]: https://github.com/LM1LC3N7/gladys-sf-bay-transit/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-sf-bay-transit/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-sf-bay-transit/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-sf-bay-transit/releases/tag/v0.1.1
