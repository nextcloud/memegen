<!--
  - SPDX-FileCopyrightText: 2023 Nextcloud GmbH and Nextcloud contributors
  - SPDX-License-Identifier: AGPL-3.0-or-later
-->
# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

## 2.1.0 - 2026-12-09

### Added

- Added support for Nextcloud 36

### Changed

- Stop writing debug messages about deprecated annotations to the log
- Update dependencies & translations

### Removed

- Nextcloud 33 support

### Fixed

- Show the "Searching…" and "No results" messages of the meme picker
- Show the name of the meme in the link preview widget

## 2.0.2 - 2026-08-19

### Added

- Added support for Nextcloud 35

### Changed

- Import from @nextcloud/vue/functions/registerReference
- Update dependencies

## 2.0.1 - 2026-04-16

### Added

- Added support for Nextcloud 34

### Changed

- Remove the top margin of the caption dialog
- Update the GitHub workflows
- Update dependencies

## 2.0.0 - 2025-11-21

### Added

- Added support for Nextcloud 33
- Use lazy config values

### Changed

- Migrate to Vue 3
- Update the GitHub workflows
- Update dependencies

### Removed

- Nextcloud 27 to 32 support

## 1.1.3 - 2025-05-16

### Changed

- Update Psalm
- Update dependencies

### Fixed

- Update the CSP nonce fetch method

## 1.1.2 - 2025-04-09

### Changed

- Add REUSE compliance
- Show the meme in the link preview up to 550 px high
- Update the GitHub workflows
- Update dependencies

## 1.1.1 - 2025-01-11

### Added

- Added support for Nextcloud 31 and 32

### Changed

- Update dependencies

## 1.1.0 - 2024-07-25

### Added

- Added support for Nextcloud 30

### Changed

- Update the GitHub workflows
- Update dependencies

## 1.0.8 - 2024-03-14

### Added

- Added support for Nextcloud 29

### Changed

- Update the GitHub workflows
- Update dependencies

### Fixed

- Fix link generation when submitting
- Fix attribution logo background size
- Fix caps dialog overflow behaviour
- CSS style fixes

## 1.0.6 - 2023-10-02

### Added

- Translations

### Fixed

- Icon colouring in the apps menu

## 1.0.5 - 2023-09-26

### Fixed

- Remove unnecessary files from the App Store build
- Remove the unnecessary search provider
- Visible name of the app

## 1.0.4 - 2023-09-22

### Fixed

- More errors in the Makefile

## 1.0.3 - 2023-09-22

### Fixed

- More app skeleton-creator errors in the Makefile

## 1.0.2 - 2023-09-21

### Fixed

- GitHub Actions error

## 1.0.1 - 2023-09-21

### Fixed

- Versioning
- Licensing
- Build errors

## 1.0.0 - 2023-09-20

### Added

- Initial release for Nextcloud 27 and 28
