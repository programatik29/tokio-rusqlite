# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog], and this project adheres to
[Semantic Versioning].

# Unreleased

# 0.11.0 (17 Dec 2026)
- **updated**: [rusqlite] version to `0.44.0` (bundled SQLite `3.55.0`).
- **breaking**: [rusqlite] is re-exported, so its API changes apply here.
  The `vtab` lifetime is removed and `VTab` must be `Send` (`vtab` feature),
  and `ffi::Error::extended_code` is now `NonZero<i32>`.

# 0.10.0 (20 Nov 2026)
- **updated**: [rusqlite] version to `0.43.0` (bundled SQLite `3.54.1`).
- **breaking**: [rusqlite] is re-exported, so its API changes apply here.
  `prepare`, `prepare_cached`, and `execute` now reject empty or comment-only
  SQL with `Error::Empty` (`execute_batch` is unchanged).
  `Connection::column_metadata` and `Statement::column_metadata` return
  `Option<CString>` instead of `Option<&CStr>` (`column_metadata` feature),
  `Filters::in_values` is a `FallibleStreamingIterator<Item = RawValue>`
  (`vtab` feature), and `ChangesetIter::start_strm` takes `& &mut dyn Read`
  (`session` feature).
- **fixed**: three use-after-frees reachable from safe code (`column_metadata`,
  `vtab`, `session`) and a panic when parsing a `time::OffsetDateTime` from
  fewer than 8 characters, all inherited from rusqlite `0.42.0`.

# 0.9.0 (11 Nov 2026)
- **updated**: [rusqlite] version to `0.42.0` (bundled SQLite `3.54.1`).
- **added**: `wal` and `codec` feature flags (`codec` requires `sqlcipher` or
  `bundled-sqlcipher`).
- **breaking**: [rusqlite] is re-exported, so its API changes apply here.
  `Statement::columns`, `column_names`, and `columns_with_metadata` now return
  iterators, `zeroblob` takes a `u64`, and the MSRV is now Rust 1.89.

# 0.8.0 (6 Sep 2026)
- **updated**: [rusqlite] version to `0.40.1`.
- **updated**: Clippy lint name from `empty_enum` to `empty_enums`.

# 0.7.0 (16 Nov 2025)
- **added**: all 42 feature flags of rusqlite are now available for configuration.
  > [rusqlite]'s bundled feature flag is now not a default option, you need to specify it manually.

# 0.6.1 (16 Nov 2025)
- **updated**: [rusqlite] version to 0.37.
- **updated**: error handling ergonomics by introducing generic parameter to Error type, eliminating the need for repetitive `.map_err(|e| e.into())` conversions.

# 0.6.0 (20 Sep 2024)

- **updated**: [rusqlite] version to `0.32`.
- **added**: `bundled` feature corresponding to `rusqlite/bundled` feature.
- **added**: Implement `From<rusqlite::Connection>` for `Connection`.
- **removed**: async `Connection::from` implementation instead added above.

# 0.5.1 (13 Feb 2024)

- **updated:** To latest [rusqlite] version (`0.31`).
- **added**: Reexported all names from `rusqlite` crate.

# 0.5.0 (25 Nov 2023)

- **updated:** To latest [rusqlite] version (`0.30`).
- **added:** Added `params` macro export from `rusqlite` crate.
- **breaking:** `Connection::call` now takes `tokio_rusqlite::Result` instead
  of `rusqlite::Result`.
- **added:** Added `Error::Other` variant for application
  specific errors.
- **added:** Added `Connection::call_unwrap` method.

# 0.4.0 (3 April 2023)

- **added:** Added `Connection::close` method.
- **added:** Added `tokio_rusqlite::Error` type.
- **breaking:** All `Connection` methods now return `Result<_, tokio_rusqlite::Error>`.
- **updated:** To latest [rusqlite] version (`0.29`).

# 0.3.0 (16 Sep 2022)

- **updated:** To latest [rusqlite] version (`0.28`).

# 0.2.0 (13 July 2022)

- **changed:** Now using unbounded `crossbeam-channel` instead of bounded
  `std::sync::mpsc` channel internally.
- **changed:** Channel send errors in background database thread are now
  ignored instead of panicking.

# 0.1.0 (25 April 2022)

- Initial release.

[rusqlite]: https://crates.io/crates/rusqlite
[Keep a Changelog]: https://keepachangelog.com/en/1.0.0/
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
