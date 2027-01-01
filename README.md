# whatwg_url

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/whatwg-url/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/whatwg-url/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/whatwg-url@v0.2.0 --name whatwg_url`
> **Docs & Benchmarks:** [blood-libs.github.io/whatwg-url/](https://blood-libs.github.io/whatwg-url/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.843 ms | 1.409 ms | **Blood 1.67× faster** |
| WASM32 `Oz` gz | 41.9 KiB | 83.3 KiB | -50% |
| Native ELF / RSS | 276.9 KiB / 1888 KiB | 525.8 KiB / 2396 KiB | -47% ELF |
| LLVM Tests | 44/44 passed (2.48s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A pure-Blood implementation of the **[WHATWG URL Living Standard](https://url.spec.whatwg.org/)**, percent-encoding sets, `application/x-www-form-urlencoded` (`QueryPairs` / `URLSearchParams`), and IDNA / Punycode (RFC 3492 + NonTransitional UTS #46), inspired by [`servo/rust-url`](https://github.com/servo/rust-url).

- **100% pure Blood (`v0.0.26`):** `caps: []`, `0 unsafe`, zero I/O, zero external dependencies.
- **Portable everywhere:** native targets, Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Flat compact storage:** stores a single canonical `serialization: str` plus `u32` byte offsets (`scheme_end`, `username_end`, `host_start`, `host_end`, `path_start`, `query_start`, `fragment_start`), giving zero-allocation `view str` getters (verified with `@budget(max_heap_allocs: 0)`).
- **Full WPT conformance:** passes **1,143 / 1,143** Web Platform Tests (`869 / 869` `urltestdata.json` + `274 / 274` `setters_tests.json`) plus **25 / 25** RFC 3492 Punycode vectors and internal offset-invariant checks.

## Installation

```sh
blood pkg add github:Blood-Libs/whatwg-url@v0.2.0 --name whatwg_url
```

## Quick Start

### Parsing, Inspection, and Relative Resolution

```blood
let u: whatwg_url.Url = whatwg_url.Url.parse(
    "https://alice:s3cr3t@café.example:8443/a/b/c?x=1&y=two#sec"
)?

assert u.as_str() == "https://alice:s3cr3t@xn--caf-dma.example:8443/a/b/c?x=1&y=two#sec"
assert u.scheme() == "https"
assert u.username() == "alice"
assert u.password() == .Some("s3cr3t")
assert u.host_str() == .Some("xn--caf-dma.example")
assert u.port() == .Some(8443u16)
assert u.path() == "/a/b/c"
assert u.query() == .Some("x=1&y=two")
assert u.fragment() == .Some("sec")

// Relative resolution (`join` / `parse_with_base`)
let next: whatwg_url.Url = u.join("../d/page.html?ok=1")?
assert next.as_str() == "https://alice:s3cr3t@xn--caf-dma.example:8443/a/d/page.html?ok=1"
```

### IPv4, IPv6, and IDNA / Punycode

```blood
// WHATWG shorthand / hex / octal IPv4
let v4: whatwg_url.Url = whatwg_url.Url.parse("http://0300.168.0xF0/")?
assert v4.as_str() == "http://192.168.0.240/"

// Canonical RFC 5952 IPv6 + embedded IPv4
let v6: whatwg_url.Url = whatwg_url.Url.parse("http://[::ffff:192.0.2.128]:8080/")?
assert v6.host_str() == .Some("[::ffff:c000:280]")

// Direct Punycode and IDNA helpers
assert whatwg_url.punycode_encode("bücher")? == "bcher-kva"
assert whatwg_url.punycode_decode("bcher-kva")? == "bücher"
assert whatwg_url.domain_to_ascii("faß.ExAmPlE")? == "xn--fa-hia.example"
assert whatwg_url.domain_to_unicode("xn--caf-dma.example") == "café.example"
```

### `QueryPairs` (`URLSearchParams`)

```blood
let params: whatwg_url.QueryPairs = whatwg_url.QueryPairs.parse("?b=1&a=hello+world&b=2")
assert params.get("a") == .Some("hello world")
assert params.get_all("b") == ["1", "2"]

params.set("b", "only")
params.append("lang", "blood")
params.sort() // Stable WHATWG UTF-16 code-unit sort
assert params.to_string() == "a=hello+world&b=only&lang=blood"
```

### Mutators and `Origin`

```blood
let u: whatwg_url.Url = whatwg_url.Url.parse("https://example.com/old?a=1#frag")?
u.set_scheme("http")?
u.set_host(.Some("api.example.org"))?
u.set_port(.Some(8080u16))?
u.set_path("/v2/items")
u.set_query(.Some("page=2"))
u.set_fragment(.None)
assert u.as_str() == "http://api.example.org:8080/v2/items?page=2"

let origin: whatwg_url.Origin = u.origin()
assert origin.is_tuple()
assert origin.ascii_serialization() == "http://api.example.org:8080"

let file_url: whatwg_url.Url = whatwg_url.Url.parse("file:///etc/hosts")?
assert file_url.origin().is_opaque()
assert !whatwg_url.Origin.same_origin(file_url.origin(), file_url.origin())
```

### Percent-Encoding

```blood
assert whatwg_url.utf8_percent_encode("hello world?", whatwg_url.PATH) == "hello%20world%3F"
assert whatwg_url.utf8_percent_encode("a+b&c=d", whatwg_url.COMPONENT) == "a%2Bb%26c%3Dd"
assert whatwg_url.percent_decode_utf8("caf%C3%A9")? == "café"
```

## WHATWG Parity Matrix

| Feature Area | Status | Notes |
|---|---|---|
| Basic URL parser & relative resolution | Complete | **869 / 869** WPT `urltestdata.json` passing |
| Special schemes (`http`, `https`, `ws`, `wss`, `ftp`, `file`) | Complete | Default port elision, backslash normalization, `file:` & Windows drive letter quirks |
| Non-special & opaque-path URLs (`mailto:`, `data:`, `urn:`, `blob:`) | Complete | Anarchist `/.` prefix round-tripping, opaque trailing-space handling |
| IPv4 host parser | Complete | Decimal, octal (`0`), hex (`0x`/`0X`), 1–4 part shorthand, trailing dot, `ends_in_a_number` |
| IPv6 host parser & serializer | Complete | `::` compression, embedded IPv4, canonical RFC 5952 longest-zero compression |
| IDNA / Punycode (RFC 3492 + UTS #46) | Substantially complete | **25 / 25** RFC 3492 vectors; NonTransitional UTS #46 mapping, `xn--` validation, strict DNS mode |
| Percent-encoding & decoding | Complete | `CONTROLS`, `FRAGMENT`, `QUERY`, `SPECIAL_QUERY`, `PATH`, `USERINFO`, `COMPONENT`, `FORM_URLENCODED`, custom `AsciiSet` |
| `QueryPairs` (`URLSearchParams`) | Complete | `parse`, `get`, `get_view`, `get_all`, `has`, `has_value`, `append`, `set`, `delete`, `delete_value`, stable UTF-16 `sort`, `to_string` |
| Component mutators & DOM quirks | Complete | **274 / 274** WPT `setters_tests.json` passing; offset invariants checked after every mutation |
| `Origin` (Tuple vs Opaque + `blob:`) | Complete | `same_origin`, `ascii_serialization`, `unicode_serialization` |
| Flat offset representation | Complete | Zero-alloc `view str` getters verified via `@budget(max_heap_allocs: 0)` |

## Known Limitations

- **Full Unicode UCD tables in UTS #46:** To stay lightweight, zero-dependency, and fast to compile for `wasm32-unknown-unknown`, `idna.blood` implements NonTransitional UTS #46 label-separator normalization, fullwidth/mathematical alphanumeric compatibility mapping, UTS #46 ignored/disallowed code points, Unicode simple case folding (`std.text.fold_char`), Latin combining-diacritic NFC composition, and `xn--` validity + canonical re-encoding checks. It does **not** embed the full multi-megabyte Unicode UCD Bidi Rule (RFC 5893), ContextJ/ContextO joiner tables, or full-Unicode NFC/NFKC decomposition tables for every script.
- **Legacy HTML query encoding overrides:** Query strings are always percent-encoded as UTF-8; legacy non-UTF-8 document encoding overrides (e.g. Shift_JIS / Windows-1252) are not implemented.
- **Pure core (`caps: []`):** OS-coupled helpers from `servo/rust-url` (`from_file_path`, `to_file_path`, `socket_addrs`) are intentionally omitted so the package requires zero capabilities and runs cleanly on `wasm32-unknown-unknown`.
- **Opaque `Origin` equality:** Because pure Blood (`caps: []`) has no global mutable counter, derived `std.Eq` on `Origin` is reflexive (`Origin.Opaque == Origin.Opaque` is `true` for structural equality and map usage). Always use `Origin.same_origin(a, b)` for WHATWG security-boundary checks where two opaque origins are never same-origin.

## Running Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `servo/rust-url` (`url` 2.5.x + `idna` 1.1.0) using identical fixtures, identical FNV-1a 64-bit output checksums (`9416870798137239864`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse 1,500 absolute URLs (ASCII, auth, ports, dot segments, IDNA/Punycode domains, IPv4/IPv6, ws/ftp/mailto/data) and resolve 800 relative URL pairs with `query_pairs` decoding and component mutations (`set_path`, `set_fragment`).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.843 ms/call | 1.409 ms/call | **Blood 1.67× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1888 KiB | 2396 KiB | -21% |
| **Native ELF binary** (stripped release) | 276.9 KiB | 525.8 KiB | -47% |
| **Release build time** (cold) | 2.1s | 12.6s | 6.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.556 ms/call | 2.142 ms/call | **Blood 1.38× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 154.8 KiB / **53.2 KiB** | 250.5 KiB / 90.4 KiB | -41% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 106.6 KiB / **41.9 KiB** | 192.2 KiB / 83.3 KiB | -50% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=44 executed=44 passed=44 failed=0 skipped=0 refused=0` (2.48s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, single-pass canonical ASCII fast paths, stack IPv4/IPv6 & IDNA decoding, SIMD percent-encoding LUTs, and single-allocation mutators flipped the lead against Servo's mature `rust-url` to **Blood 1.67× faster natively** (`0.843 ms` vs `1.409 ms`) and **1.38× faster in WASM32** — while passing 1,143/1,143 WPT tests with 19 `@budget(max_heap_allocs: 0)` getters, -47% ELF, -50% `Oz` gzipped WASM, and -21% RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License and Credits

Licensed under the [MIT License](LICENSE).
Design, architecture, and conformance suite inspired by [`servo/rust-url`](https://github.com/servo/rust-url) (MIT / Apache-2.0) and the [WHATWG URL Living Standard](https://url.spec.whatwg.org/). See [NOTICE.md](NOTICE.md) for full third-party attribution.
