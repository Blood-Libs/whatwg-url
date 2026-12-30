# Third-Party Notices and Attribution

This package (`whatwg_url`) is an independent, clean-room implementation of the
[WHATWG URL Living Standard](https://url.spec.whatwg.org/) written in pure Blood `v0.0.26`
(`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native
builds, the Blood VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

- **Project:** `rust-url` (`servo/rust-url`)
- **Repository:** <https://github.com/servo/rust-url>
- **Commit studied:** `a714e477d1c0413a5bc190d50ca6fbca19fd6892` (2026-12-24, PR #1194)
- **Original License:** Dual-licensed under Apache License, Version 2.0 or MIT License
- **Original Authors:** The rust-url developers (Servo project and contributors)

The flat canonical serialization + `u32` offset architecture, component getters and mutators,
`percent_encoding` `AsciiSet` model, `form_urlencoded` semantics, RFC 3492 Punycode algorithm,
and test harness design were studied from `servo/rust-url` and re-implemented idiomatically
in pure Blood.

## Standards and Conformance Test Suites

- **WHATWG URL Living Standard:** <https://url.spec.whatwg.org/>
- **Web Platform Tests (WPT) URL test suite:**
  - `urltestdata.json` and `setters_tests.json` (imported via `servo/rust-url` from
    `web-platform-tests/wpt` commit `876fe001f2279b96e7c6b9e8970dc92c484835ff`,
    BSD 3-Clause / W3C Test Suite License).
- **RFC 3492 (Punycode):** Bootstring algorithm and test vectors (including test cases
  from `punycode.js`, MIT License).
- **RFC 5952:** Canonical IPv6 text representation.
- **Unicode UTS #46:** IDNA compatibility processing (NonTransitional).
