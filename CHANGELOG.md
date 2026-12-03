# Changelog

## Unreleased

## v1.2.0

- Add request timeouts and resilient retries with jitter, capped `Retry-After` handling, and safe retries for transient request failures.
- Reuse a pooled HTTP session per `HttpClient`, with configurable `pool_size` and `close()`/context-manager cleanup.
- Update supported pandas and cryptography dependency ranges.

## v1.1.2

- Add helpers to convert API responses to pandas DataFrames and Series, including timestamp alignment and timezone handling.
- Validate timeseries IDs and improve datetime parsing in response helpers.
- Update dependency requirements.

## v1.1.1

- Add state-parent support and a `resetState` option for subscription PATCH requests.
- Allow other API clients to reuse the timeseries environment.
- Require Python 3.10 or newer.

## v1.1.0

- Sync SDK updates, including authentication and usage examples, request debugging, and source-layout improvements.

## v1.0.3

- [PR #14](https://github.com/equinor/omnia-timeseries-python/pull/14) - Add support for protobuf data response via `accept` header in data requests