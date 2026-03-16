# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-03-16

Updates the repository URL since splitting `javac` into a separate git repository.
Updates the `rust-version` to 1.88 since the implementation uses if let chains.

## [0.1.1] - 2026-02-27

### Fixed

Force english language locale for redirected `javac` output, in order to parse `[wrote ...]` lines correctly. ([#769](https://github.com/jni-rs/jni-rs/pull/769))

## [0.1.0] - 2026-01-11

### Added

- Initial implementation

[unreleased]: https://github.com/jni-rs/javac/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/jni-rs/javac/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/jni-rs/javac/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/jni-rs/javac/releases/tag/v0.1.0
