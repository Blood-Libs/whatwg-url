# whatwg_url

A pure-Blood implementation of the **[WHATWG URL Living Standard](https://url.spec.whatwg.org/)**, percent-encoding sets, `application/x-www-form-urlencoded` (`QueryPairs` / `URLSearchParams`), and IDNA / Punycode (RFC 3492 + NonTransitional UTS #46), inspired by [`servo/rust-url`](https://github.com/servo/rust-url).

- **100% pure Blood (`v0.0.26`):** `caps: []`, `0 unsafe`, zero I/O, zero external dependencies.
- **Portable everywhere:** native targets, Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Flat compact storage:** stores a single canonical `serialization: str` plus `u32` byte offsets (`scheme_end`, `username_end`, `host_start`, `host_end`, `path_start`, `query_start`, `fragment_start`), giving zero-allocation `view str` getters (verified with `@budget(max_heap_allocs: 0)`).
- **Full WPT conformance:** passes **1,143 / 1,143** Web Platform Tests (`869 / 869` `urltestdata.json` + `274 / 274` `setters_tests.json`) plus **25 / 25** RFC 3492 Punycode vectors and internal offset-invariant checks.

## Installation

```sh
blood pkg add github:Blood-Libs/whatwg-url@v0.1.0 --name whatwg_url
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

## License and Credits

Licensed under the [MIT License](LICENSE).
Design, architecture, and conformance suite inspired by [`servo/rust-url`](https://github.com/servo/rust-url) (MIT / Apache-2.0) and the [WHATWG URL Living Standard](https://url.spec.whatwg.org/). See [NOTICE.md](NOTICE.md) for full third-party attribution.
