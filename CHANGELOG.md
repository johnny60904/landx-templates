# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [5.1.0] - 2026-12-18

### Added

- Added alternative input aliases for the `--license` parameter, allowing users to specify supported license using common identifier formats.

- Added license identifier normalization for alternative formats, converting accepted inputs into their corresponding canonical SPDX identifiers.

## [5.0.0] - 2026-12-18

### Removed

- Removed nonessential custom short aliases from template parameters, retaining only `-sdkv`, `-cn`, and `-tfm`.

## [4.0.2] - 2026-12-13

### Changed

- Replaced Windows-style path separators `(\)` with forward slashes `(/)` in generated project and solution references to improve cross-platform path compatibility.