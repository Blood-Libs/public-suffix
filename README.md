# `public_suffix` — Pure Blood Zero-Alloc Mozilla Public Suffix List (PSL), eTLD+1 & RFC 6265 Cookie Guard

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/public-suffix/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/public-suffix/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/public-suffix@v0.1.0 --name public_suffix`
> **Docs & Benchmarks:** [blood-libs.github.io/public-suffix/](https://blood-libs.github.io/public-suffix/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.786 ms | 1.342 ms | **Blood 1.71× faster** |
| WASM32 `Oz` gz | 6.2 KiB | 20.2 KiB | -69% |
| Native ELF / RSS | 154.0 KiB / 1856 KiB | 323.7 KiB / 2700 KiB | -52% ELF |
| LLVM Tests | 51/51 passed (0.88s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O, zero-allocation **Mozilla Public Suffix List (PSL)** parser, flat-arena
reversed-label trie engine, RFC 3492 Punycode codec, and RFC 6265 §5.3 cookie-domain / same-site
validator in pure **Blood `v0.0.26`**, modeled on the official Mozilla Public Suffix List
specification and [`rushmorem/publicsuffix`](https://github.com/rushmorem/publicsuffix) (`2.3.0`,
MIT/Apache-2.0).

Directly closes the multi-label Public Suffix List gap noted in HTTP cookie jars (preventing
supercookies on `co.uk`, `com.br`, `github.io`, `*.compute.amazonaws.com`, `*.kobe.jp`, etc.)
with zero external dependencies and zero host imports on `wasm32-unknown-unknown`.

## Capabilities & Scope

- **Official Mozilla PSL Parser (`list.blood`, `error.blood`):**
  - `List.parse(bytes)`, `List.parse_str(s)`, `List.parse_with(bytes, opts)`, `List.parse_with_punycode(bytes)`, and programmatic `List.new()` / `List.add_rule(rule, section)`.
  - Recognizes `// ===BEGIN ICANN DOMAINS===`, `// ===END ICANN DOMAINS===`, `// ===BEGIN PRIVATE DOMAINS===`, and `// ===END PRIVATE DOMAINS===` section markers, `//` comments, blank lines, CRLF, UTF-8 BOMs, and whitespace-delimited rule tokens.
  - Supports exact rules (`com`, `co.uk`, `ide.kyoto.jp`), wildcard rules (`*.ck`, `*.mm`, `*.sch.uk`, `*.kawasaki.jp`, `*.compute.amazonaws.com`), exception rules (`!www.ck`, `!city.kawasaki.jp`), deep multi-label rules, UTF-8 IDN labels (`食狮.中国`, `公司.cn`), and optional RFC 3492 Punycode A-label indexing (`xn--...`).
  - Validates UTF-8 via an 8-byte SWAR ASCII fast path (`validate_utf8_offset`) and reports precise line/offset `PslError` diagnostics (`EmptyLabel`, `ExceptionAtFirstLabel`, `InvalidList`, `InvalidRule`, `ListNotUtf8Encoded`).
- **Flat-Arena Reversed-Label Trie (`list.blood`):**
  - Compiles an entire PSL into **3 contiguous buffers** (`Vec<TrieNode>` 16 B/node, `Vec<EdgeSlot>` 16 B/slot open-addressing hash table, and a single lowercase `Vec<u8>` label pool), with `TrieNode.wildcard_child` dedicated to O(1) 1-cycle wildcard lookup without hashing.
  - **0 heap allocations per query** (`@budget(max_heap_allocs: 0)` proven in the Blood BIR VM):
    - `List.suffix(name)` / `List.domain(name)` (ICANN + Private)
    - `List.suffix_icann(name)` / `List.domain_icann(name)` (ICANN-only isolation)
    - `List.suffix_private(name)` / `List.domain_private(name)` (Private-only isolation)
    - `List.suffix_raw(name)` / `List.domain_raw(name)` (unvalidated `psl-types` raw parity)
    - `List.find_info(name)` / `List.find_info_filtered(name, eff_len, filter)`
  - `@derive(Copy)` zero-alloc borrowed result types `Suffix` (24 B) and `Domain` (40 B) returning original-case slices directly from the caller's input (`from { name }`), supporting trailing FQDN dots (`example.co.uk.`), `.trim()`, `.root_label()`, `.is_known()`, `.typ()`, `.is_icann()`, `.is_private()`, `.eq_bytes()`, and `.eq_ci()`.
  - Implements the implicit `*` rule for unlisted TLDs (`is_known() == false`, `typ() == .None`) and rejects malformed hosts (empty, leading `.`, `..`, control/whitespace bytes, invalid UTF-8).
- **High-Level Zero-Alloc Helpers (`helpers.blood`):**
  - `List.is_public_suffix(host)`, `List.is_known_public_suffix(host)`, `List.is_icann_public_suffix(host)`
  - `List.is_registrable_domain(host)`
  - `List.same_site(host_a, host_b)` and `List.same_site_icann(host_a, host_b)`
  - `List.is_cookie_domain_allowed(request_host, cookie_domain)` and `List.is_cookie_domain_allowed_icann(request_host, cookie_domain)` — full RFC 6265 §5.1.3 & §5.3 + PSL enforcement (including leading-dot normalization, host-only exception on exact public suffix match, and IPv4/IPv6 literal protection).
- **Pure RFC 3492 Punycode Codec (`punycode.blood`):**
  - `punycode_encode`, `punycode_decode`, `label_to_ascii`, `label_to_unicode`, `domain_to_ascii`, `domain_to_unicode` verified against official RFC 3492 §7.1 and Mozilla PSL IDN vectors.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero network or filesystem I/O — compiles identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** All query methods (`suffix`, `domain`, `suffix_icann`, `domain_icann`, `suffix_private`, `domain_private`), all high-level helpers (`is_public_suffix`, `is_registrable_domain`, `same_site`, `is_cookie_domain_allowed`), and validators (`is_valid_host`, `validate_utf8_offset`) are verified at `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Exhaustively tested:** 51 tests covering every official Mozilla PSL `tests.txt` vector (including wildcards, `!` exceptions, US K12, CJK IDNs, and Punycode `xn--...`), upstream `publicsuffix 2.3.0` `tests/list.rs` parity, RFC 3492 vectors, RFC 6265 cookie rules, hash-table rehash stress, `std.Tape` algebraic properties, and zero-trap fuzzing.

## Installation

Add `public_suffix` to your `package.blood`:

```blood
Package {
    name: "my_http_client"
    src: "."
    deps: [
        Dep { name: "public_suffix", git: "https://github.com/Blood-Libs/public-suffix", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parsing & Zero-Alloc Suffix / eTLD+1 Lookups

```blood
let psl: str = """
// ===BEGIN ICANN DOMAINS===
com
co.uk
jp
*.kobe.jp
!city.kobe.jp
*.ck
!www.ck
// ===END ICANN DOMAINS===
// ===BEGIN PRIVATE DOMAINS===
github.io
*.compute.amazonaws.com
// ===END PRIVATE DOMAINS===
"""

let list: public_suffix.List = public_suffix.List.parse_str(psl)?

if list.domain("WWW.Example.CO.UK") is .Some(d) {
    assert public_suffix.bytes_eq(d.as_bytes(), "Example.CO.UK")
    assert public_suffix.bytes_eq(d.suffix().as_bytes(), "CO.UK")
    assert public_suffix.bytes_eq(d.root_label(), "Example")
    assert d.is_icann()
}

// Wildcard + exception precedence (`*.ck` vs `!www.ck`)
assert list.domain("test.ck").is_none()
if list.domain("www.ck") is .Some(d) {
    assert d.eq_bytes("www.ck")
    assert d.suffix().eq_bytes("ck")
}

// ICANN-only vs Private isolation
if list.domain("alice.github.io") is .Some(d) {
    assert d.eq_bytes("alice.github.io") && d.is_private()
}
if list.domain_icann("alice.github.io") is .Some(d) {
    assert d.eq_bytes("github.io") && d.is_icann()
}
```

### RFC 6265 §5.3 Cookie-Domain & Same-Site Protection (`@budget(max_heap_allocs: 0)`)

```blood
assert list.is_cookie_domain_allowed("api.example.co.uk", ".example.co.uk")
assert !list.is_cookie_domain_allowed("api.example.co.uk", ".co.uk")
assert !list.is_cookie_domain_allowed("alice.github.io", "github.io")
assert list.is_cookie_domain_allowed("localhost", "localhost")

assert list.same_site("a.example.co.uk", "B.EXAMPLE.CO.UK.")
assert !list.same_site("alice.github.io", "bob.github.io")
assert list.same_site_icann("alice.github.io", "bob.github.io")
```

### Internationalized Domains (UTF-8 & RFC 3492 Punycode)

```blood
let idn_list: public_suffix.List = public_suffix.List.parse_with_punycode(psl_with_idns)?
assert idn_list.domain("www.食狮.公司.cn").is_some()
assert idn_list.domain("www.xn--85x722f.xn--55qx5d.cn").is_some()
assert public_suffix.domain_to_ascii("食狮.中国")? == "xn--85x722f.xn--fiqs8s"
assert public_suffix.domain_to_unicode("xn--85x722f.xn--fiqs8s")? == "食狮.中国"
```

## Parity & Coverage vs `publicsuffix 2.3.0` + Mozilla PSL Spec

| Feature | `publicsuffix 2.3.0` (`psl-types 2.0.11`) | Blood `public_suffix` `0.1.0` | Notes |
|---|---|---|---|
| Parser (`BEGIN/END ICANN` & `PRIVATE`, `//` comments, whitespace) | Yes (`FromStr` / `from_bytes`) | Yes (`List.parse` / `parse_str` / `parse_with`) | Also handles UTF-8 BOM, CRLF, `END` markers |
| Exact, wildcard (`*`), and exception (`!`) rules | Yes | Yes | Dedicated O(1) `wildcard_child` slot |
| Implicit `*` rule for unlisted TLDs | Yes (`is_known() == false`, `typ() == None`) | Yes | Exact parity |
| Trailing-dot FQDN (`example.co.uk.`) & `.trim()` | Yes | Yes | Preserves original input slice & case |
| Case-insensitive lookup (`WWW.Example.CO.UK`) | Optional (`feature = "anycase"`) | Built-in zero-alloc | 0 heap allocations per query |
| Invalid host rejection (`.com`, `a..b`, `""`, control chars) | Caller must pre-filter (see `tests/list.rs`) | Built-in (`suffix`/`domain`) + `suffix_raw`/`domain_raw` | Full Mozilla PSL `tests.txt` compliance out of the box |
| ICANN-only & Private-only queries | Wrapper types (`IcannList`, `PrivateList`) | Direct methods (`suffix_icann`, `domain_icann`, `suffix_private`, `domain_private`) | Consistent section filtering at every label depth |
| Punycode / IDN (`xn--...`) | Optional (`feature = "punycode"` via `idna`) | Built-in RFC 3492 (`ParseOptions.with_punycode()`) | Zero external dependencies |
| High-level helpers (`is_public_suffix`, `same_site`, RFC 6265 cookies) | Not included | Built-in (`@budget(max_heap_allocs: 0)`) | Closes HTTP cookie jar multi-label PSL gap |
| Data structure & allocation footprint | Per-node `HashMap` + per-label `String` | Flat 3-buffer arena (`Vec<TrieNode>`, `Vec<EdgeSlot>`, `Vec<u8>`) | 0 rehashes on typical PSL corpora, 0 allocs/query |
| Freestanding `wasm32-unknown-unknown` | With `default-features = false` | Always (`caps: []`, `0 unsafe`, `0` host imports) | Native + WASM32 + BIR VM |

## Limitations

- **Sans-I/O & no bundled list data (`caps: []`):** By design this package ships no embedded snapshot of `public_suffix_list.dat` (which changes frequently and adds ~230 KiB to every binary) and performs no HTTP/filesystem I/O. Applications embed or fetch `public_suffix_list.dat` and pass its bytes to `List.parse` or `List.parse_with_punycode`.
- **Full UTS #46 IDNA mapping:** `punycode.blood` implements RFC 3492 Bootstring encoding/decoding with ASCII and Latin-1 case folding; full Unicode UTS #46 normalization/mapping tables (e.g., `ß` -> `ss`, fullwidth dots) are out of scope for v0.1.0 and callers needing full UTS #46 preprocessing should normalize hostnames before lookup.

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `publicsuffix` 2.3.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`13574140159212658584`), ABBA interleaving, and `5×` liveness gates. Full harness and all 250 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 247-public-suffix Benchmark Workload (Mozilla PSL Parsing & 4,000-Host Suffix/eTLD+1 Lookups)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.786 ms/call | 1.342 ms/call | **Blood 1.71× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1856 KiB | 2700 KiB | -31% |
| **Native ELF binary** (stripped release) | 154.0 KiB | 323.7 KiB | -52% |
| **Release build time** (cold) | 2.2s | 2.5s | 1.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.908 ms/call | 1.658 ms/call | **Blood 1.82× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 18.6 KiB / **8.2 KiB** | 51.2 KiB / 21.6 KiB | -62% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 11.5 KiB / **6.2 KiB** | 42.9 KiB / 20.2 KiB | -69% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=51 executed=51 passed=51 failed=0 skipped=0 refused=0` (0.88s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.71× faster natively** (`0.786 ms` vs `1.342 ms`) and **Blood is 1.82× faster in WASM32** (-69% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -31% Peak RSS.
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

## License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
