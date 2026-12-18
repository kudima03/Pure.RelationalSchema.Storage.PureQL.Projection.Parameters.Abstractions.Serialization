# Changelog

All notable changes to `Pure.RelationalSchema.Storage.PureQL.Projection.Parameters.Abstractions.Serialization` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0-preview.1.0.0] - 2026-12-18

### Changed

- **Breaking:** Update `Pure.Primitives` to 4.1.0, whose `Equals` throws `NotSupportedException`. Comparing two parameters, or two parameter types, read from JSON with `Equals` therefore throws too, as do calls that use it, such as `List<T>.Contains`. Previously it returned `false` even for equal values. Compare their names and values instead, e.g. `a.Value.TextValue == b.Value.TextValue`.
- The JSON format is unchanged, and so is the JSON of date, time and datetime parameters. Only text you make yourself with `String(ITime)` or `String(IDateTime)` of `Pure.Primitives`, such as `new StringParameter(new String(time))`, is now written as `Pure.Primitives` renders it since 4.0.0: `10:30:00.500123000` instead of `10:30:0.500.123`. JSON written before still reads back as it is.

## [0.1.0-preview.0.2.0] - 2026-11-11

### Added

- Support for .NET 11 (`net11.0` target framework).

### Changed

- Update `Pure.Primitives` to 3.8.0 and `Pure.RelationalSchema.Storage.PureQL.Projection.Parameters.Abstractions` to 0.1.0-preview.0.3.0.

## [0.1.0-preview.0.1.0] - 2026-11-01

### Added

- `PureQLParametersConverters`: the `System.Text.Json` converters of the query parameter abstractions, the package's only public type. `IParameterType` is written as `{"name","nullable"}`, `IParameter` as `{"type","value"}` with the value as cell text, and `IListParameter` with its `items` as well. An object with `items` reads as a list parameter, whose `value` may be left out and is then built from the items. The converters do not use reflection and are AOT-compatible.

[Unreleased]: https://github.com/kudima03/Pure.RelationalSchema.Storage.PureQL.Projection.Parameters.Abstractions.Serialization/compare/0.1.0-preview.1.0.0...HEAD
[0.1.0-preview.1.0.0]: https://github.com/kudima03/Pure.RelationalSchema.Storage.PureQL.Projection.Parameters.Abstractions.Serialization/compare/0.1.0-preview.0.2.0...0.1.0-preview.1.0.0
[0.1.0-preview.0.2.0]: https://github.com/kudima03/Pure.RelationalSchema.Storage.PureQL.Projection.Parameters.Abstractions.Serialization/releases/tag/0.1.0-preview.0.2.0
[0.1.0-preview.0.1.0]: https://github.com/kudima03/Pure.RelationalSchema.Storage.PureQL.Projection.Parameters.Abstractions.Serialization/releases/tag/0.1.0-preview.0.1.0
