# Changelog

All notable changes to this project are documented in this file.

## 8.0.4 - 2026-12-01

### Fixed

- `Money::format()` with a `$locale` no longer prints a negative zero for currencies whose Intl fraction digits differ from ISO 4217: `Money::format(-0.4, 'IQD', locale: 'en_US')` returned `"-IQD 0"` and now returns `"IQD 0"`. The amount is compared with Intl's own formatted zero instead of being rounded with the ISO 4217 digits.

### Changed

- The internal `Support\Assert` and `Support\Excerpt` helpers moved to `Pharaonic\Readable`, and `Support\Intl` became `Pharaonic\Readable\Services\Integration\IntlService`. They stay `@internal` and are not part of the public API.
- The documentation has an upgrade guide.
- CI runs validation, style, static analysis, tests, the security audit and an archive check in order, behind one quality gate.

## 8.0.3 - 2026-10-11

### Fixed

- `$decimals` above 100 throws `InvalidArgumentException` in `Number::format()`, `Number::compact()`, `Number::percentage()`, `Bytes::format()`, `Money::format()` and `Money::compact()`. Very large values used to exhaust memory with a fatal error or return wrong digits: `Number::format(1.5, 2147483648)` returned `"2"`.
- Exception messages quote at most 50 bytes of the value they reject, so a huge input no longer ends up whole in a message or a log.

### Compatibility

- Decimals from 0 to 100 format exactly as before.

## 8.0.2 - 2026-10-11

### Changed

- The development tooling moved to Pest, Pint and PHPStan at level `max`. `composer check` now validates `composer.json`, checks the code style, runs static analysis and the tests, and audits the dependencies. The library's output is unchanged.

## 8.0.1 - 2026-10-08

### Fixed

- Documentation: the overview feature cards lost their inline code examples on pharaonic.dev, leaving text such as ", , , and". They are now written as plain text.

## 8.0.0 - 2026-10-08

### Added

- Framework-agnostic, domain-based API under `Pharaonic\Readable`.
- `Arr::isNull()`, `Arr::isMultidimensional()` and `Arr::isList()`.
- `Str::initials()`.
- `Number::format()`, `Number::compact()`, `Number::percentage()`, `Number::ordinal()` and `Number::spell()`.
- `Bytes::format()` with SI (`KB`, default) and IEC (`KiB`) units, and `Bytes::parse()`.
- `Money::format()`, `Money::compact()` and `Money::fractionDigits()` with ISO 4217 minor units.
- `Duration::format()` and `Duration::between()`.
- Optional `ext-intl` support through a `$locale` argument; a built-in English formatter is used otherwise.
- Consistent half-up rounding, carry-over to the next unit (`999 999 B` is `1 MB`), and no negative zero (`-0.00`) in any formatter.

### Compatibility

- PHP 8.0 on the `8.0.x` line.
- No framework dependency; only `ext-mbstring` is required.
