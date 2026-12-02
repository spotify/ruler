# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Added supper for Android Gradle Plugin 7.4.x

### Security

- Updated SnakeYAML to 2.7 to fix the deserialization vulnerability in 1.30 (CVE-2022-1471)

## [2.0.0-alpha-2] - 2023-03-31

### Added

- Published ruler-cli JAR as a separate artifact

## [2.0.0-alpha-1] - 2023-03-31

### Added

- Added ruler-cli to allow usage of Ruler from non-Gradle build systems

### Changed

- Extracted non-Gradle specific code to ruler-common

