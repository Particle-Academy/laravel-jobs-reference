# Changelog

All notable changes to `laravel-jobs-reference` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This is a
reference application, not a published package, so it carries no version numbers; changes
accumulate under `Unreleased`.

> **History before 2026-11-08 is not recorded here.** This file starts with the change that
> introduced it; earlier work is described by the git log.

## [Unreleased]

### Security

- Patch the committed Nette Utils lock to 4.1.7 for
  PKSA-n1cr-865k-z8y6 (GHSA-hccp-p4jh-xqp3), preserving the existing
  application constraints and every other locked package.

- The lockfile moves laravel/framework to 13.49.0, nesbot/carbon to 3.16.1 and the
  Symfony components to patched releases, closing the advisories published up to
  December 2026, and laravel/pint to its patched release.

- The lockfile moves league/commonmark to 2.11.1 (GHSA-3jp3-hwvj-8g9p): crafted
  Markdown could use up a site's memory.

- Patch the Axios lock to 1.23.0 for GHSA-6746-99mh-37fc (unsafe inherited unsubscribe during fetch AbortSignal cleanup), removing its now-unused proxy-from-env child. Application version ranges are unchanged.

- Patch the committed Guzzle dependency lock to 8.8.1 for GHSA-2g6w-c7gx-fxj8
  (URI reparse host-check bypass), with its required promises 3.2.0 and PSR-7
  3.7.0 children. Existing package constraints are unchanged.

- Patch the Vite development dependency tree for GHSA-p4f5-76q4-ffq7; dev-server only; the published package is unchanged.

### Changed

- Widened the `particle-academy/laravel-jobs` range from `^0.5` to `>=0.5 <2.0` (safe: only adds candidates; nothing to do).
- Widened the `@particle-academy/job-board` range from `^0.5.0` to `>=0.5.0 <2.0` (safe: only adds candidates; nothing to do).
- CI: re-pin org third-party allowlist to 2614224
- Raised the `php` requirement from `^8.3` to `^8.4`, the kit 0.5 platform floor. CI already ran on 8.4; nothing to do unless you run this app on PHP 8.3.

### Fixed

- **Running the tests could wipe the development database.** `phpunit.xml` set
  `DB_CONNECTION=sqlite` and `DB_DATABASE=:memory:` as plain `<env>` entries. When the process
  environment already sets `DB_CONNECTION` (many hosting setups do, and so do local tools that
  give every process its dev database), a plain `<env>` does not override it, and Laravel
  reads `$_SERVER` before `$_ENV`. The suite then ran against that real database, and
  `RefreshDatabase` dropped its tables. `DB_CONNECTION`, `DB_DATABASE` and `DB_URL` are now
  forced with both `<env force="true">` and `<server force="true">`, with a comment saying
  why. A new test, `tests/Unit/TestDatabaseIsolationTest.php`, checks that the suite's
  default connection is an in-memory sqlite database. It failed before this fix with
  `DB_CONNECTION=pgsql` in the environment, and passes after.
