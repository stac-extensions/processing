# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Optional `parameters` field in the `processing:expression` object to provide the values applied to the expression.
- Expression format `ogcapi-processes`, and recommendation to employ profile URIs as `format`.
- Relation type `has_provenance` to refer to a persistent provenance record of the processing execution.
- Example combining `processing:expression` with `parameters` and [Application Extension](https://github.com/stac-extensions/application)
  applied to *OGC API - Processes* and *Common Workflow Language (CWL)* example.

### Changed

- Relation type `processing-execution` can refer to a persistent copy of the execution record.

### Deprecated

### Removed

### Fixed

## [v1.3.0] - 2026-10-14

### Added

- Relation type `processing-validation`
- The fields can be used in Asset Templates
- The fields can be used in Provider Objects in Item Properties and Assets
- The JSON Schema validates the fields in Collection summaries
- Relation type `source_for` for forward provenance (inverse of `derived_from`)
- `processing:datastrip_id` to identify the part of a datatake that the ground segment processed as one unit

### Changed

- The fields are not required anymore
- Updated examples to STAC 1.1.0

## [v1.2.0] - 2024-05-09

### Added

- `processing:version` field to describe the primary software version of workflow version that produced the data
- `processing:datetime` field to describe when the processing happened
- `processing-execution` relation type to link to the processing execution that produced the data.
- `processing-software` relation type to link to the processing execution that produced the data.

## [v1.1.0] - 2022-01-07

### Added

- `processing:expression` to describe how the data has been processed.
- Relation type `processing-expression` to externally describe how the data has been processed.

### Changed

- Updated examples to STAC 1.0.0

### Fixed

- The JSON Schema is more strict and should not have issues with missing required fields in Collections any longer
  [#3](https://github.com/stac-extensions/processing/issues/3), [#8](https://github.com/stac-extensions/processing/issues/8), [#16](https://github.com/stac-extensions/processing/issues/16)

## [v1.0.0] - 2021-03-08

Initial independent release, see [previous history](https://github.com/radiantearth/stac-spec/commits/4a841605ad83a16f45fcb88ed90117d6c77a7f04/extensions/processing)

### Changed

- `processing:lineage` now allows CommonMark for rich-text representation ([#950](https://github.com/radiantearth/stac-spec/issues/950))

[Unreleased]: <https://github.com/stac-extensions/processing/compare/v1.3.0...HEAD>
[v1.3.0]: <https://github.com/stac-extensions/processing/compare/v1.2.0...v1.3.0>
[v1.2.0]: <https://github.com/stac-extensions/processing/compare/v1.2.0...v1.1.0>
[v1.1.0]: <https://github.com/stac-extensions/processing/compare/v1.1.0...v1.0.0>
[v1.0.0]: <https://github.com/stac-extensions/processing/tree/v1.0.0>
