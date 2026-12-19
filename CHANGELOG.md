# Changelog

## 0.12.0 - 2026-12-19

- Built and tested with Raven 3.19.0. No code changes were needed.

## 0.11.0 - 2026-12-18

- Built and tested with Raven 3.16.0. No code changes were needed.

## 0.10.0 - 2026-12-16

- Built and tested with Raven 3.15.0. No code changes were needed; TLS connections now run on the 3.15 event loop instead of holding a thread.

## 0.9.0 - 2026-12-16

- Built and tested with Raven 3.14.0. The protocol code works on bytes and does no character classification or trimming, so the Unicode `is_digit` and `trim` changes do not affect it.
- End-to-end tests call `std.test.skip` when `RAVEN_POSTGRES_E2E` is not set, so `rvpm test` reports them as skipped instead of passed.

## 0.8.0 - 2026-12-15

- Built and tested with Raven 3.13.0. No code changes were needed.

## 0.7.0 - 2026-12-15

- Built and tested with Raven 3.12.0. No code changes were needed.

## 0.6.0 - 2026-12-14

- Built and tested with Raven 3.11.0; requires Raven 3.11.0 or newer.
- Message framing and parsing measure and cut with `byte_len` and `byte_slice`, since `length` and `substring` now count characters. Non-ASCII queries, parameters and results keep their exact bytes.

## 0.5.0 - 2026-12-06

- Built and tested with Raven 3.9.0; requires Raven 3.9.0 or newer.

## 0.4.0 - 2026-11-23

- Cache parameterized queries as named prepared statements per connection, so repeated queries skip parsing and can use a generic plan. A stale statement is prepared again and retried once. `set_statement_cache(false)` turns it off for transaction-mode poolers, and `cached_statements()` reports the count.

## 0.3.1 - 2026-11-22

- Report a plain "the server did not answer as PostgreSQL" error when the port runs something else, instead of a message size error.

## 0.3.0 - 2026-11-21

- Ported to Raven 3 syntax; requires Raven 3.0.1 or newer.

## 0.2.0 - 2026-07-15

- Guarantee complete socket writes for startup and query messages.
- Validate backend message sizes and fixed-format protocol messages.
- Reject invalid NUL-containing startup, password, and query values.
- Reject excess bind parameters before encoding the query.
- Validate result-set ordering and row column counts.
- Drain unsupported multiple-result and COPY exchanges so connections remain reusable.
- Expand protocol and Docker end-to-end recovery coverage.
- Test PostgreSQL 16 and 17 with Raven 2.26.1 in CI.

## 0.1.0 - 2026-06-29

- Initial release.
