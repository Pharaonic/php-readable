# Contributing

Contributions are welcome. Please follow the workflow below before opening a pull request.

## Supported PHP versions

Each release line targets exactly one PHP version, and the branch name tells you which:

```text
8.0.x → PHP 8.0
8.1.x → PHP 8.1
8.2.x → PHP 8.2
8.3.x → PHP 8.3
8.4.x → PHP 8.4
8.5.x → PHP 8.5
8.6.x → PHP 8.6
...
```

Code on a branch must not use syntax or functions introduced after that branch's PHP version.

## Setup

Fork the repository, then clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/php-readable.git
cd php-readable
composer install
```

Add the original repository as `upstream`:

```bash
git remote add upstream https://github.com/Pharaonic/php-readable.git
```

## Choose the target branch

Check out the branch that matches the PHP version you are targeting. For a bug fix, use the oldest line that has the bug:

```bash
git checkout 8.6.x
git pull upstream 8.6.x
```

## Create a working branch

```bash
git checkout -b fix/compact-rounding
```

Recommended prefixes:

```text
feature/
fix/
refactor/
test/
docs/
```

## Make your changes

- Keep each change focused.
- Add or update tests for behavior changes, covering zero, negative, boundary and invalid input.
- Keep the built-in (no `$locale`) output deterministic; locale-specific output belongs behind Intl.
- Keep the scope narrow: human-friendly representation of values. Slugs belong to `php-slugify`, Hijri dates to `php-hijri`, and framework integration to framework packages.
- Preserve backward compatibility whenever possible and document any output change in `CHANGELOG.md`.
- Update `/docs` when the public API or usage changes.
- Add an entry to `CHANGELOG.md` under `Unreleased`.
- Do not introduce breaking changes without discussing them in an issue first.

## Run checks

```bash
composer test           # Pest
composer analyse        # PHPStan (level max)
composer format:check   # Pint; `composer format` fixes the style
composer security       # Composer audit
composer check          # composer validate --strict and all of the above
```

All checks must pass. CI also runs the tests with the lowest allowed dependency versions and without `ext-intl`.

## Push and open a pull request

```bash
git push origin fix/compact-rounding
```

Open the pull request against the version branch you started from, and fill in the pull request template. Maintainers port fixes from the oldest affected line to the newer lines, so do not submit the same change to several branches.

## Code of Conduct

This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## Security

Do not report security vulnerabilities through public issues. See [SECURITY.md](SECURITY.md).
