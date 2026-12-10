# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [2.11.1] - 2026-12-04

### Added

- Add Transifex translations link to README

### Changed

- Make the plugin compatible with the Content Security Policy

<<<<<<< HEAD
## [2.11.0] - 2026-10-05

### Added

- GLPI 12 compatibility
=======
### Fixed

- Fewer SQL queries when generating inventory numbers, especially with the massive actions

## [2.10.1] - 2026-10-05
>>>>>>> b1d348a (Perf: read the configuration once per request (#180))

### Fixed

- A special character wrongly displayed in french, on Inventory number generation's tab
- CI: fix Psalm cache directory, drop the stray `glpi-project/tools` composer dependency, declare a unique composer autoloader suffix

## [2.10.0] - 2025-12-24

### Added

- Implement `CustomAsset` capacity for automatic inventory number generation.

## [2.9.0] - 2025-09-30

### Added

- GLPI 11 compatibility

## [2.8.6] - 2024-11-08

- Update translations

## [2.8.5] - 2024-06-11

### Fixed

- fix error during plugin update (#93)

## [2.8.4] - 2024-05-17

## Added

- Show generated number in popup message (#85)

## Fixed

- Fix undefined index `is_active` (#69)
