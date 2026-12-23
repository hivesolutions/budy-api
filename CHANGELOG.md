# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

* Calls to set the marketing source of orders and bags, and to send the storefront visits - [#18](https://github.com/hivesolutions/budy-api/issues/18)

### Changed

* Titles in the steps of the CI workflows
* Python release candidate dropped from the CI, as its image is frozen at 3.10.0rc2
* Python 3.15 in the continuous integration pipeline
* Releases built on Python 3.15
* Line endings of the files normalized to LF

### Fixed

*

## [0.7.0] - 2026-10-14

### Added

* Support for setting the notes of an order - [#193](https://github.com/hivesolutions/ustore-neo/issues/193)

## [0.6.0] - 2026-10-14

### Added

* Support for setting the gift slip option of an order

## [0.5.1] - 2026-05-31

### Fixed

* Paging support when listing a customer's orders

## [0.5.0] - 2023-05-03

### Added

* Support for the `Store` API endpoints
* Support for the `set_store_order` method

### Changed

* Renamed project using a dash

## [0.4.0] - 2022-11-30

### Changed

* Renamed project using a dash

## [0.3.1] - 2022-06-25

### Changed

* GitHub Actions based deployment

## [0.3.0] - 2022-06-25

### Added

* Support for the `quote_product` method
