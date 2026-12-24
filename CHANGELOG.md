# Changelog

This library adheres to [Semantic Versioning](https://semver.org/) and [Keep a CHANGELOG](https://keepachangelog.com/en/1.0.0/).

## Unreleased

### Changed

- The minimum PHP version is now 8.4.
- CI tests PHP 8.4, 8.5 and 8.6.

## 2,0.6

### Fixed

- Fixed an issue where omitting the `--block_name` argument would cause no blocks to be matched.

## 2.0.5

### Changed

- Updated package `alleyinteractive/wp-match-blocks` to ^4.3.

## 2.0.4

### Changed

- Updated package `alleyinteractive/wp-type-extensions` to ^4.0.

## 2.0.3

### Fixed

- Removed nonexistent `boot` command from the list of available commands.

## 2.0.2

### Changed

- Updated package `alleyinteractive/wp-type-extensions` to ^3.0.
- Removed non-existent `@phpunit` script from `composer.json`.
- CI: Added PHP 8.4 to the test matrix.

## 2.0.1

- Updated the minimum version of `wp-bulk-task` to ^1.0.

## 2.0.0

### Changed

- The minimum PHP version is now 8.2.

## 1.2.0

### Changed

- The post object is now passed to the `alley_block_audit_block_type_details` and `alley_block_audit_{$block_name}_block_type_details` filters.

## 1.1.0

### Changed

- The post object is now passed to the `alley_block_audit_block_type_example_url` filter.

## 1.0.0

Initial release.
