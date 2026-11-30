# Change Log

This file contains all the notable changes done to the Ballerina Auth package through the releases.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- [Fix LDAP group lookup matching other users' groups when the username contains a `*`](https://github.com/ballerina-platform/ballerina-library/issues/9717)
- [Fix LDAP authentication panicking when the user DN ends with a backslash](https://github.com/ballerina-platform/ballerina-library/issues/9708)
- [Fix LDAP group lookup not escaping the `memberUid` value for posixGroup user stores](https://github.com/ballerina-platform/ballerina-library/issues/9717)
- [Fix LDAP authentication looking up a different user when the username contains `\*`](https://github.com/ballerina-platform/ballerina-library/issues/9943)

## [2.14.1] - 2026-10-08

### Added
- Add the `file-user-store-with-client-auth` example, a real-world API gateway example using file user store Basic Auth

### Changed
- [[#9132] Updated Keywords and Reformat README for Connector Store Discoverability](https://github.com/ballerina-platform/ballerina-library/issues/9132)
- Upgrade Gradle to 9.5.1 and the Ballerina Gradle plugin to 4.0.0

## [2.12.0] - 2024-088-20

- This version maintains compatibility with dependencies without any external changes.

## [2.11.1] - 2024-08-01

### Fixed
- [Fix Incorrect Username and Password Extraction](https://github.com/ballerina-platform/ballerina-library/issues/6773)

## [2.11.0] - 2024-05-03

- This version maintains compatibility with dependencies without any external changes.

## [2.10.0] - 2023-09-15

- This version maintains compatibility with dependencies without any external changes.

## [2.9.0] - 2023-06-30

- This version maintains compatibility with dependencies without any external changes.

## [2.8.0] - 2023-06-01

- This version maintains compatibility with dependencies without any external changes.

## [2.7.0] - 2023-04-10

- This version maintains compatibility with Lang Update 5 without any external changes.

## [2.6.0] - 2023-02-20

- This version maintains compatibility with Lang Update 4 without any external changes.

## [2.5.0] - 2022-11-29

### Changed
- [API Docs Updated](https://github.com/ballerina-platform/ballerina-standard-library/issues/3463)

## [1.1.0-alpha8] - 2021-04-22

### Changed
- [Improve error messages and log messages](https://github.com/ballerina-platform/ballerina-standard-library/issues/1242)

## [1.1.0-alpha6] - 2021-04-02

### Changed
- [Remove encrypted and hashed password support](https://github.com/ballerina-platform/ballerina-standard-library/issues/1214)
- Remove usages of `checkpanic` for type narrowing

## [1.1.0-alpha5] - 2021-03-19

### Added
- [Enable Basic Auth file user store support](https://github.com/ballerina-platform/ballerina-standard-library/issues/862)

### Changed
- Refactor debug logs
- Update error types and log API
- [Update SecureSocket API of LDAP](https://github.com/ballerina-platform/ballerina-standard-library/issues/1215)

## [1.1.0-alpha4] - 2021-02-20

### Added
- Add unit tests for authentication with LDAP user store
