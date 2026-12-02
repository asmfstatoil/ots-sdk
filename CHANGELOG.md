# Changelog

## Unreleased

- Add request timeouts and resilient retries with jitter, capped `Retry-After` handling, and safe retries for transient request failures.
- Reuse a pooled HTTP session per `HttpClient`, with configurable `pool_size` and `close()`/context-manager cleanup.

## v1.0.3

- [PR #14](https://github.com/equinor/omnia-timeseries-python/pull/14) - Add support for protobuf data response via `accept` header in data requests