# Changelog

All notable changes to `public_suffix` (`Blood-Libs/public-suffix`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Errors, Options & Zero-Alloc Byte Helpers (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `PslError` (`EmptyLabel`, `ExceptionAtFirstLabel`, `InvalidList`,
    `InvalidRule`, `ListNotUtf8Encoded`), `SectionType` (`Icann`, `Private`), `SectionFilter`
    (`All`, `IcannOnly`, `PrivateOnly`), and `ParseOptions` presets (`standard()`,
    `with_punycode()`, `raw_icann()`, `raw_private()`).
  - 8-byte SWAR UTF-8 validator (`validate_utf8_offset`), zero-allocation hostname validator
    (`is_valid_host`), ASCII case-folding (`ascii_lower`), and dot-ignoring byte comparators.
- **Borrowed Zero-Alloc Result Types (`types.blood`):**
  - `@derive(Copy)` `SuffixInfo`, `Suffix` (24 bytes), `Domain` (40 bytes), and `ListStats`
    returning raw slices directly from the caller's input hostname (`from { name }`) with `.trim()`,
    `.root_label()`, `.is_fqdn()`, `.typ()`, `.is_known()`, `.is_icann()`, `.is_private()`,
    `.eq_bytes()`, `.eq_ci()`, and `.to_str()`.
- **Flat-Arena Reversed-Label Trie & PSL Parser (`list.blood`):**
  - 3-allocation contiguous representation (`Vec<TrieNode>` 16 B/node, `Vec<EdgeSlot>` 16 B/slot
    flat open-addressing hash table, contiguous lowercase `Vec<u8>` label pool) with O(1)
    `wildcard_child` links.
  - Full Mozilla PSL parser (`List.parse`, `List.parse_str`, `List.parse_with`,
    `List.parse_with_punycode`, `List.add_rule`) handling `BEGIN/END ICANN DOMAINS` and
    `BEGIN/END PRIVATE DOMAINS`, comments, CRLF, UTF-8 BOMs, exact rules, wildcards `*`, and
    exceptions `!`.
  - Zero-allocation lookups (`suffix`, `domain`, `suffix_icann`, `domain_icann`, `suffix_private`,
    `domain_private`, `suffix_raw`, `domain_raw`, `find_info`) verified at
    `@budget(max_heap_allocs: 0)`.
- **RFC 3492 Punycode Codec (`punycode.blood`):**
  - Pure Blood Bootstring encoder and decoder (`punycode_encode`, `punycode_decode`,
    `label_to_ascii`, `label_to_unicode`, `domain_to_ascii`, `domain_to_unicode`) enabling
    transparent lookup of `xn--...` internationalized suffixes without external dependencies.
- **High-Level Zero-Alloc Helpers (`helpers.blood`):**
  - `is_public_suffix`, `is_known_public_suffix`, `is_icann_public_suffix`,
    `is_registrable_domain`, `same_site`, `same_site_icann`, and RFC 6265 §5.3 + PSL
    `is_cookie_domain_allowed` / `is_cookie_domain_allowed_icann`.
- **Verification Suite (`psl_tests.blood`, `property_tests.blood`):**
  - 51 BIR VM tests covering all official Mozilla PSL `tests.txt` vectors, upstream
    `publicsuffix 2.3.0` parity, RFC 3492 test vectors, RFC 6265 cookie-domain security rules,
    flat edge-table rehash stress, 4 `@budget(max_heap_allocs: 0)` proofs, 5 `std.Tape` algebraic
    property suites, and 2 arbitrary-byte zero-trap fuzz tests.
