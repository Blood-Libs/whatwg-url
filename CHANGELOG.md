# Changelog

All notable changes to `whatwg_url` (Blood) are documented in this file.

## [0.2.0] - 2026-12-30

### Performance

Major single-pass parser, host/IDNA, percent-encoding, query, and mutator optimization pass preserving 100% public API compatibility, `caps: []`, `0 unsafe`, and `@budget(max_heap_allocs: 0)` on all 19 URL getters:

- **Single-pass canonical & special URL fast paths (`parser.blood`, `origin.blood`):**
  - Added whole-URL single-pass canonical fast path (`try_parse_canonical_special_url`) that detects already-canonical ASCII HTTP/HTTPS/WS/WSS URLs in one linear scan and clones the serialization in a single `memcpy` with zero intermediate allocations; when only path/query/fragment require normalization, bulk-copies the canonical authority prefix directly without re-scanning the host.
  - Added single-allocation `parse_special_after_slashes_fast` building the entire normalized URL directly into one pre-sized `std.text.Builder` (`input.len() + 8`) with direct-to-builder userinfo, host, port, path, query, and fragment emission.
  - Added `PATH_SPECIAL_LUT` and single-pass `parse_path_special_fast` copying clean multi-segment runs across `/` via `push_str_range` (`memcpy`) while preserving full WHATWG dot-segment (`.` / `..` / `%2e` / `%2E`), backslash, tab/newline, and percent-encoding semantics; also added single-pass `parse_query_fast`, `parse_fragment_fast`, `parse_query_and_fragment_fast`, and `parse_opaque_path_fast`.
  - Added zero-clone `parse_url_with_base_ref(raw_input, base_url)` borrowing `base_url` without cloning, pre-sizing the `Builder` to `base.len + rel.len + 16`, and fast-skipping scheme scans for relative prefixes (`/`, `?`, `#`, `.`).
  - Added `@inline` length + byte dispatch in `SchemeType.from_scheme` and `default_port` prioritizing `"https"` and `"http"`.
- **Zero-allocation stack IPv4/IPv6 & IDNA / Punycode (`host.blood`, `idna.blood`):**
  - Replaced `Vec<u64>` splits in `parse_ipv4_bytes` with a stack-allocated `[u64; 4]` parser and added quick last-byte rejection in `ends_in_a_number_bytes`, fast `push_u8_dec` serialization in `Ipv4Addr.write_into`, and LUT-driven `parse_ipv6_bytes`.
  - Added direct-to-builder `parse_special_host_into` bypassing intermediate `str` allocations and skipping `percent_decode` when no `%` is present.
  - Added 256-byte `PUNY_DIGIT_LUT`, LUT-based `is_forbidden_host_byte` / `is_forbidden_domain_byte`, ASCII-first + Latin-1 (`0xC0..=0xFF`) fast paths in `uts46_map_scalars_bytes`, stack-allocated `[u32; 64]` `uts46_map_scalars_stack` for domains `<= 64` bytes, stack-allocated `validate_xn_label_only` (`[u8; 64]` + `[u32; 64]`) for `xn--` labels `<= 64` bytes, and direct-to-builder `domain_to_ascii_into_bytes`.
- **SIMD-accelerated percent-encoding & `QueryPairs` (`percent.blood`, `query.blood`):**
  - Added 256-byte compile-time LUTs (`HEX_DECODE_LUT`, `URL_BYTE_FLAGS`, `FORM_KEEP_LUT`) and single-pass `encode_str_range_flag_into` using `push_str_range`.
  - Optimized `percent_decode`, `percent_decode_utf8`, `percent_decode_utf8_lossy`, and `form_urldecode_bytes` with SIMD `std.bytes.find_byte` / `find_byte2`, bulk `push_bytes`, inline `std.bytes.to_str_ascii` zero-alloc fast path, and zero-copy `Vec.into_str()` / `Vec.into_str_lossy()`.
  - Added `form_urldecode_str_range` and `form_urlencoded_parse_str` (used by `QueryPairs.parse` and `Url.query_pairs`) avoiding redundant UTF-8 re-validation on clean UTF-8 inputs, plus SIMD `&`/`=` scanning and pre-sized `Vec.with_capacity<QueryPair>(4u64)`.
- **Single-allocation URL mutators & slice-indexed getters (`url.blood`):**
  - Rewrote `set_path`, `set_query`, and `set_fragment` into single-allocation `std.text.Builder` rebuilds (reducing `set_path` from 6 allocations to 1) and switched getters to direct `[u8]` slice indexing while keeping all 19 `@budget(max_heap_allocs: 0)` proofs intact.

### Tests

- Added `perf_fastpath_tests.blood` (+5 test suites, 44/44 total passing): fast-path vs tab-injected slow-path parity, Latin-1 `0xC0..=0xFF` case-fold parity, stack (`<= 64B`) vs heap (`> 64B`) IDNA parity, `join` + mutator parity, `QueryPairs` parity, and 9 formal `@budget(max_heap_allocs: 1)` / `@budget(max_heap_allocs: 0)` allocation proofs.

## [0.1.0] - 2026-12-29

- Initial pure-Blood (`caps: []`, `0 unsafe`) implementation of the WHATWG URL Living Standard, percent-encoding sets, `application/x-www-form-urlencoded` (`QueryPairs`), and IDNA / Punycode (RFC 3492 + UTS #46) with 1,143 WPT URL test vectors and 19 zero-allocation getter budget proofs.
