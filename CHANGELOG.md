# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.1.html).

## [unreleased]

## [2.3.0] - 2026-12-21

### Changed

- Updated spring boot version to `4.2.1`
- Updated `springdoc` version to `3.3.0`. It is built on `swagger-core` `3.0.0` (Jackson 3), so generated projects no longer bring Jackson 2 transitively
  - `generator-rest` stays on `springdoc` `3.2.0` (last version on `swagger-core` `2.2.x`) because `swagger-parser` `2.1.x` still requires `swagger-core` `2.2.x`
- Updated `swagger-parser` version to `2.1.49`
- Updated `jackson-databind-nullable` version to `0.2.13`
- Updated `zjsonpatch` version to `0.6.4`
- Updated `maven-model` version to `3.10.3`
- Updated `spring-shell` version to `4.0.4`
- Updated `jacoco-maven-plugin` version to `0.8.16`
- Updated `flatten-maven-plugin` version to `1.10.1`
- Updated `maven-enforcer-plugin` version to `3.7.0`
- Updated `central-publishing-maven-plugin` version to `0.12.0`
- Updated Maven wrapper distribution to `3.10.3`
- Updated generator-cli generated projects parent version (`archetype-parent-spring-boot`) to `2.3.0`

## [2.2.0] - 2026-09-29

### Changed

- Completed the migration from Jackson 2 to Jackson 3: apigen code no longer uses any `com.fasterxml.jackson.databind.*` / `com.fasterxml.jackson.core.*` API
  - Replaced `com.flipkart.zjsonpatch:zjsonpatch:0.4.16` with `io.github.vishwakarma:zjsonpatch:0.6.3` (new maintained coordinates with Jackson 3 support) and migrated `ApigenResponseConverterFilter` to `Jackson3JsonPatch`
  - Removed the explicit `com.fasterxml.jackson.core:jackson-databind:2.20.1` dependency from archetype-core
  - Replaced deprecated `JsonNode.asText()` calls with `JsonNode.asString()`
- Updated spring boot version to `4.1.1`
- Updated `springdoc` version to `3.1.1`
- Updated `swagger-parser` version to `2.1.48`
- Updated `jackson-databind-nullable` version to `0.2.11`
- Updated `maven-model` version to `3.9.16`
- Updated `archunit` version to `1.5.1`
- Updated `maven-compiler-plugin` version to `3.16.0`
- Updated `maven-source-plugin` version to `3.4.0`
- Updated `flatten-maven-plugin` version to `1.8.0`
- Updated `central-publishing-maven-plugin` version to `0.11.0`
- Updated Maven wrapper distribution to `3.9.16`

### Fixed

- Updated generator-cli generated projects parent version (`archetype-parent-spring-boot`) to `2.2.0`

## [2.1.1] - 2026-06-17

### Fixed

- Fixed generator-cli not working

## [2.1.0] - 2026-06-15

### Changed

- Updated spring boot version to `4.1.0`
- Updated `swagger-parser` version to `2.1.44`
- Updated `jackson-databind-nullable` version to `0.2.10`
- Updated `commons-io` version to `2.22.0`
- Updated `springdoc` version to `3.0.3`
- Updated `archunit` version to `1.4.2`
- Updated `spring-shell` version to `4.0.3` and migrated generator-cli to its new API
- Updated `maven-enforcer-plugin` version to `3.6.3`
- Updated `jacoco-maven-plugin` version to `0.8.15`
- Updated `maven-compiler-plugin` version to `3.14.1`
- Migrated from Jackson 2 to Jackson 3: renamed `com.fasterxml.jackson.databind.*` and `com.fasterxml.jackson.core.*` imports to `tools.jackson.*` across archetype-core, generator-core, and generator-cli; replaced `JsonNullableModule` with `JsonNullableJackson3Module`; removed `spring-boot-jackson2` workaround from all pom files

## [2.0.3] - 2026-04-01

### Changed

- Updated spring boot version to `4.0.5`

## [2.0.2] - 2026-02-03

### Changed

- Updated spring boot version to `4.0.2`

### Fixed

- Allow no value in `Filter` validation of `Value` content, required for null conditions

## [2.0.1] - 2026-01-21

### Fixed

- Wrong `utils` package name in `generator-rest`
- Wrong `parent` value in generated `pom.xml` from `generator-cli`

## [2.0.0] - 2025-12-01

### Added

- CLI support for project generation

### Changed
- Updated spring boot version to `4.0.0`
- Updated `swagger-parser` version to `2.1.36`
- Updated `maven-model` version to `3.9.11`
- Updated `commons-io` version to `2.21.0`
- Updated `jackson-databind-nullable` version to `0.2.8`
- Updated `mapstruct` version to `1.6.3`
- Updated `springdoc` version to `3.0.0`
- Update the `jackson.version` to `2.20.1` to avoid using jackson 3 until all required dependencies support it (JsonNullable does not support it yet)

## [1.2.5] - 2025-09-23

### Changed
- Updated spring boot version to `3.5.6`

## [1.2.4] - 2025-08-25

### Changed
- Updated spring boot version to `3.5.5`

## [1.2.3] - 2025-08-11

### Changed
- Updated spring boot version to `3.5.4`

## [1.2.2] - 2025-06-25

### Changed
- Updated apache bean utils to `1.11.0`

## [1.2.1] - 2025-06-25

### Changed
- Updated spring boot version to `3.5.3`

## [1.2.0] - 2025-05-26

### Changed
- Updated spring boot version to `3.5.0`

## [1.1.3] - 2025-05-06

### Changed
- Updated spring boot version to `3.4.5`

## [1.1.2] - 2025-03-24

### Changed
- Updated spring boot version to `3.4.4`

## [1.1.1] - 2025-01-17

### Changed
- Optimized search tuple management

## [1.1.0] - 2025-01-10

### Changed
- Updated spring boot version to `3.4.1`

## [1.0.1] - 2024-11-11

### Changed
- Updated spring boot version to `3.3.5`

## [1.0.0] - 2024-10-15

### Changed
- Updated spring boot version to `3.3.4`
- Update to use Java 21

## [0.6.2] - 2024-09-02

### Changed
- Updated spring boot version to `3.3.3`
 
## [0.6.1] - 2024-08-01

### Changed
- Fix traceId propagation to response when its origin is not the request header
- Updated spring boot version to `3.3.2`

## [0.6.0] - 2024-07-16

### Changed
- Updated spring boot version to `3.3.1`
- Updated `jsonpatch` version to `0.4.16`
- Updated `springdoc` version to `2.6.0`
- Updated `swagger-parser` version to `2.1.22`
- Updated `maven-model` version to `3.9.8`
- Updated `commons-io` version to `2.16.1`
- Updated the id annotation field generation strategy when is uuid

## [0.5.0] - 2024-01-16

### Changed
- Updated spring boot version to `3.2.1`
- Updated database metadata detection for custom Apigen functions

## [0.4.1] - 2023-11-22

### Changed
- Updated spring boot version to `3.0.12`

## [0.4.0] - 2023-03-29

### Added
- Filter developer friendly builders
- Partial support to polymorphic requests
- Support for null filters

### Changed
- Fix problem with parent-child controller generation
- Updated spring boot version to `3.0.1`
- Updated `springdoc` version to `2.0.2`

## [0.3.0] - 2023-01-09

### Added
- Support for nullable in OpenAPI file interpretation
- Partial support for non json (`application/json`) mime types
- Support for parent-child entity endpoints generation
- Support for PATCH endpoints
### Changed
- Enhance the code generation mechanism to allow to extend and replace by custom code generation strategies
- Generated non paginated controller endpoints for list and search if the OpenAPI file specifies it
- Allow to customize the standard api response
- Allow to customize the field implementation type for properties
- Honor default OpenAPI object type in file interpretation
- Allow independence between basePackage and artifactId in OpenAPI extension
- Updated spring boot version to `2.7.7`
- Updated `mapstruct` version to `1.5.3.Final`
- Updated `springdoc` version to `1.6.14`
- Updated `swagger-parser` version to `2.1.10`
- Updated `maven-model` version to `3.8.7`
- Separate persistence related classes from the archetype core to another module and add it as a dependency
### Removed
- Remove dependency on `reflections` library

## [0.2.1] - 2022-06-13
### Changed
- Downgraded `reflections` version
- Updated jpa entity relations to always be lazy by default
- Fix delete endpoint generation to be able to generate no content responses 

## [0.2.0] - 2022-04-18
### Changed
- Updated spring boot version to `2.6.6`
- Update other dependencies
- Replace documentation library `springfox` by `spring-doc`
### Removed
- Configuration property `apigen.documentation.enabled`

## [0.1.1] - 2021-11-11
### Fixed
- Solve compilation error with `ApigenMapper` generated classes

## [0.1.0] - 2021-11-11
### Added
- Initial functional version of Apigen

[unreleased]: https://github.com/apiaddicts/apigen/releases/tag/2.3.0...HEAD
[2.3.0]: https://github.com/apiaddicts/apigen/releases/tag/2.3.0
[2.2.0]: https://github.com/apiaddicts/apigen/releases/tag/2.2.0
[2.1.1]: https://github.com/apiaddicts/apigen/releases/tag/2.1.1
[2.1.0]: https://github.com/apiaddicts/apigen/releases/tag/2.1.0
[2.0.3]: https://github.com/apiaddicts/apigen/releases/tag/2.0.3
[2.0.2]: https://github.com/apiaddicts/apigen/releases/tag/2.0.2
[2.0.1]: https://github.com/apiaddicts/apigen/releases/tag/2.0.1
[2.0.0]: https://github.com/apiaddicts/apigen/releases/tag/2.0.0
[1.2.5]: https://github.com/apiaddicts/apigen/releases/tag/1.2.5
[1.2.4]: https://github.com/apiaddicts/apigen/releases/tag/1.2.4
[1.2.3]: https://github.com/apiaddicts/apigen/releases/tag/1.2.3
[1.2.2]: https://github.com/apiaddicts/apigen/releases/tag/1.2.2
[1.2.1]: https://github.com/apiaddicts/apigen/releases/tag/1.2.1
[1.2.0]: https://github.com/apiaddicts/apigen/releases/tag/1.2.0
[1.1.3]: https://github.com/apiaddicts/apigen/releases/tag/1.1.3
[1.1.2]: https://github.com/apiaddicts/apigen/releases/tag/1.1.2
[1.1.1]: https://github.com/apiaddicts/apigen/releases/tag/1.1.1
[1.1.0]: https://github.com/apiaddicts/apigen/releases/tag/1.1.0
[1.0.1]: https://github.com/apiaddicts/apigen/releases/tag/1.0.1
[1.0.0]: https://github.com/apiaddicts/apigen/releases/tag/1.0.0
[0.6.2]: https://github.com/apiaddicts/apigen/releases/tag/0.6.2
[0.6.1]: https://github.com/apiaddicts/apigen/releases/tag/0.6.1
[0.6.0]: https://github.com/apiaddicts/apigen/releases/tag/0.6.0
[0.5.0]: https://github.com/apiaddicts/apigen/releases/tag/0.5.0
[0.4.1]: https://github.com/apiaddicts/apigen/releases/tag/v0.4.1
[0.4.0]: https://github.com/apiaddicts/apigen/releases/tag/v0.4.0
[0.3.0]: https://github.com/apiaddicts/apigen/releases/tag/v0.3.0
[0.2.1]: https://github.com/apiaddicts/apigen/releases/tag/v0.2.1
[0.2.0]: https://github.com/apiaddicts/apigen/releases/tag/v0.2.0
[0.1.1]: https://github.com/apiaddicts/apigen/releases/tag/v0.1.1
[0.1.0]: https://github.com/apiaddicts/apigen/releases/tag/v0.1.0
