# Changelog

All notable changes to this project are documented in this file.

## 8.6.0 - 2026-12-01

The `8.6.x` line targets PHP 8.6. Output is identical to `8.5.3`.

### Changed

- **Requires PHP `>=8.6 <8.7`.** Use the `8.5.x` line on PHP 8.5.
- PHPStan analyses against PHP 8.6.
- Development tooling moves to Pest 5 and PHPUnit 13, since Pest 4 cannot install on PHP 8.6.

## 8.5.3 - 2026-12-01

### Fixed

- `Money::format()` with a `$locale` no longer prints a negative zero for currencies whose Intl fraction digits differ from ISO 4217: `Money::format(-0.4, 'IQD', locale: 'en_US')` returned `"-IQD 0"` and now returns `"IQD 0"`. The amount is compared with Intl's own formatted zero instead of being rounded with the ISO 4217 digits.

### Changed

- The internal `Support\Assert` and `Support\Excerpt` helpers moved to `Pharaonic\Readable`, and `Support\Intl` became `Pharaonic\Readable\Services\Integration\IntlService`. They stay `@internal` and are not part of the public API.
- The documentation has an upgrade guide.
- CI runs validation, style, static analysis, tests, the security audit and an archive check in order, behind one quality gate.

## 8.5.2 - 2026-10-11

### Fixed

- `$decimals` above 100 throws `InvalidArgumentException` in `Number::format()`, `Number::compact()`, `Number::percentage()`, `Bytes::format()`, `Money::format()` and `Money::compact()`. Very large values used to exhaust memory with a fatal error, or return wrong digits with a locale: `Number::format(1.5, 100000000, false, 'en_US')` returned `"0"`.
- Exception messages quote at most 50 bytes of the value they reject, so a huge input no longer ends up whole in a message or a log.

### Compatibility

- Decimals from 0 to 100 format exactly as before.

## 8.5.1 - 2026-10-11

### Changed

- The development tooling moved to Pest, Pint and PHPStan at level `max`. `composer check` now validates `composer.json`, checks the code style, runs static analysis and the tests, and audits the dependencies. The library's output is unchanged.

## 8.5.0 - 2026-10-08

The `8.5.x` line targets PHP 8.5. Output is identical to `8.4.0`.

### Changed

- **Requires PHP `>=8.5 <8.6`.** Use the `8.4.x` line on PHP 8.4.
- `Str::initials()` uses the native `array_first()` and `array_last()`.
- PHPStan analyses against PHP 8.5, and CI falls back to PHP 8.5 on branches that are not an `8.N.x` line.

## 8.4.0 - 2026-10-08

The `8.4.x` line targets PHP 8.4. Output is identical to `8.3.0`.

### Changed

- **Requires PHP `>=8.4 <8.5`.** Use the `8.3.x` line on PHP 8.3.
- `Arr::isNull()` and `Arr::isMultidimensional()` use the native `array_any()`.
- PHPStan analyses against PHP 8.4, and CI falls back to PHP 8.4 on branches that are not an `8.N.x` line.

## 8.3.0 - 2026-10-08

The `8.3.x` line targets PHP 8.3. Output is identical to `8.2.0`.

### Changed

- **Requires PHP `>=8.3 <8.4`.** Use the `8.2.x` line on PHP 8.2.
- Class constants are typed.
- Integers are formatted with `number_format()`, which keeps them exact since PHP 8.3, instead of a hand-written digit grouping.
- PHPStan analyses against PHP 8.3, and CI falls back to PHP 8.3 on branches that are not an `8.N.x` line.

## 8.2.0 - 2026-10-08

The `8.2.x` line targets PHP 8.2. Output is identical to `8.1.0`.

### Changed

- **Requires PHP `>=8.2 <8.3`.** Use the `8.1.x` line on PHP 8.1.
- PHPStan analyses against PHP 8.2, and CI falls back to PHP 8.2 on branches that are not an `8.N.x` line.

## 8.1.0 - 2026-10-08

The `8.1.x` line targets PHP 8.1. Output is identical to `8.0.1`, except for `Duration::between()` on days with a daylight saving time change.

### Changed

- **Requires PHP `>=8.1 <8.2`.** Use the `8.0.x` line on PHP 8.0.
- `Arr::isList()` uses the native `array_is_list()`.
- `Duration::between()` uses the native `DateTimeInterface::diff()` directly. Hours on a day with a DST change now count the time that actually elapsed: 00:00 → 06:00 on a spring-forward day is `"5 hours"` (was `"6 hours"`). Whole days are unchanged.
- The test suite fails on PHP deprecations.
- PHPStan analyses against PHP 8.1, and CI falls back to PHP 8.1 on branches that are not an `8.N.x` line.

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
