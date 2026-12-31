# NOTICE

`public_suffix` (`Blood-Libs/public-suffix`) is an independent, clean-room pure Blood
implementation of the Mozilla Public Suffix List (PSL) specification, featuring a flat-arena
reversed-label trie with a single open-addressing edge hash table, zero-allocation suffix and
registrable-domain (`eTLD+1`) lookups (`@budget(max_heap_allocs: 0)`), ICANN vs. Private section
isolation, a pure RFC 3492 Punycode encoder/decoder, and RFC 6265 §5.3 + PSL cookie-domain and
same-site helpers.

## Upstream Reference Studied

- **Project:** `rushmorem/publicsuffix` (crate `publicsuffix` `2.3.0`) and `addr-rs/psl-types` (crate `psl-types` `2.0.11`)
  - **Repository:** <https://github.com/rushmorem/publicsuffix>
  - **Commit SHA studied:** `4f385ebad909b764176656cb1644fdc2d16bfa23` (GitHub HEAD and crates.io `2.3.0` `.cargo_vcs_info.json`)
  - **Crates.io Archive Checksums (SHA-256):**
    - `publicsuffix-2.3.0.crate`: `6f42ea446cab60335f76979ec15e12619a2165b5ae2c12166bef27d283a9fadf`
    - `psl-types-2.0.11.crate`: `33cb294fe86a74cbcf50d4445b37da762029549ebeea341421c7c70370f86cac`
  - **Original Author:** Rushmore Mushambi (`rushmorem`) and contributors
  - **Original Copyright:** Copyright (c) 2016 Rushmore Mushambi
  - **Original License:** Dual-licensed under MIT License / Apache License, Version 2.0 (`MIT/Apache-2.0`)

## Specifications & Data Formats Implemented

- **Mozilla Public Suffix List (PSL) Specification & Official Test Suite:**
  - <https://publicsuffix.org/list/> (maintained by the Mozilla Foundation and Public Suffix List contributors; list data licensed under MPL-2.0; official `tests.txt` test vectors dedicated to the Public Domain / CC0 1.0).
  - Covers `BEGIN/END ICANN DOMAINS` and `BEGIN/END PRIVATE DOMAINS` section markers, exact rules, wildcard (`*`) rules, exception (`!`) rules, implicit `*` rule for unlisted TLDs, FQDN trailing-dot handling, ASCII case-insensitivity, and UTF-8 / Punycode IDN labels.
- **RFC 3492 (Punycode: A Bootstring encoding of Unicode for IDNA):**
  - Clean-room encoder (`punycode_encode`, `label_to_ascii`, `domain_to_ascii`) and decoder (`punycode_decode`, `label_to_unicode`, `domain_to_unicode`).
- **RFC 6265 §5.1.3 & §5.3 (HTTP State Management Mechanism):**
  - Public-suffix supercookie prevention and domain matching (`List.is_cookie_domain_allowed`, `List.is_cookie_domain_allowed_icann`, `List.same_site`).

This repository contains no code copied verbatim from any upstream crate; all Blood source files
are original implementations written in Blood `v0.0.26` and licensed under the Apache License,
Version 2.0 (see `LICENSE`).
