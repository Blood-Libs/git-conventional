# `git_conventional` — Pure Blood Zero-Alloc Conventional Commits v1.0.0 Parser, Validator & Formatter

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/git-conventional/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/git-conventional/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/git-conventional@v0.1.0 --name git_conventional`
> **Docs & Benchmarks:** [blood-libs.github.io/git-conventional/](https://blood-libs.github.io/git-conventional/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.318 ms | 0.714 ms | **Blood 2.25× faster** |
| WASM32 `Oz` gz | 5.7 KiB | 18.6 KiB | -69% |
| Native ELF / RSS | 161.6 KiB / 1896 KiB | 316.9 KiB / 2224 KiB | -49% ELF |
| LLVM Tests | 43/43 passed (0.97s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O, zero-allocation **Conventional Commits v1.0.0** parser, validator, SemVer
bump calculator, batch stream decoder, canonical formatter, and Markdown changelog renderer in
pure **Blood `v0.0.26`**, modeled on [`crate-ci/git-conventional`](https://github.com/crate-ci/git-conventional)
(`1.1.0`).

## Capabilities & Scope

- **Zero-Alloc SIMD View API (`view.blood`, `@derive(Copy)`, `@budget(max_heap_allocs: 0)`):**
  - `parse_commit_view(input: [u8]) -> CommitView fails { ParseError }`: parses `<type>`, optional
    `(scope)`, optional `!`, `: description`, multi-paragraph `body`, and RFC 822 / `git interpret-trailers`
    footers (`:` and ` #` separators, `BREAKING CHANGE:`, `BREAKING-CHANGE:`, multi-line folded
    footers, LF & CRLF, and full Unicode `White_Space`) in a single pass with **0 heap allocations**.
  - Compact **52-byte** `@derive(Copy)` `CommitView` (fits inside a single 64-byte CPU cache line)
    with zero-copy borrowed accessors (`commit_type`, `scope`, `is_breaking`, `has_bang`,
    `description`, `body`, `breaking_description`, `footer_count`, `type_kind`, `bump_level`) and
    zero-allocation `FooterIter` (`FooterView`).
  - Accelerated with hardware SIMD scanners (`std.bytes.find_byte`, `std.bytes.find_byte2`,
    `std.bytes.find_stop_nibble`) and fast O(1) blank-line classification.
  - Zero-allocation batch stream parsers: `LengthPrefixedCommitIter` (`u32 LE` framed streams) and
    `DelimitedCommitIter` (`NUL`-delimited `git log -z --format=%B` streams).
- **Semantic Types & Owned API (`types.blood`, `parser.blood`, `error.blood`):**
  - Canonical `CommitType` constants (`FEAT`, `FIX`, `BUILD`, `CHORE`, `CI`, `DOCS`, `PERF`,
    `REFACTOR`, `REVERT`, `STYLE`, `TEST`) + arbitrary custom types with case-insensitive `std.Eq`
    (ASCII fast path + Unicode folding) and O(1) `CommitTypeKind` classification.
  - Case-insensitive `Scope` and `FooterToken`, `FooterSeparator` (`ColonSpace` / `SpaceHash`),
    `Footer`, `Commit`, standalone validators (`validate_type`, `validate_scope`,
    `validate_footer_token`), and rich `ParseError` (`ErrorKind` + byte offset + 1-based line +
    `Range` span).
  - Owned entry points: `parse_commit`, `parse_commit_bytes` (with UTF-8 validation),
    `CommitView.to_owned`, `parse_commits_nul`, and `parse_commits_length_prefixed`.
- **SemVer 2.0.0 Bump Engine (`semver_bump.blood`):**
  - `BumpLevel` (`Major`, `Minor`, `Patch`, `None`) and `BumpPolicy` (`strict_spec`, `extended`
    with `perf`/`revert` -> `Patch`, and `pre_1_0` for `0.y.z` versioning).
  - `commit_view_bump`, `commit_bump`, `compute_bump`, `compute_bump_with`,
    `compute_bump_from_messages`, and zero-allocation `compute_bump_from_stream`
    (`StreamBumpSummary`).
- **Canonical Writer & Changelog Renderer (`writer.blood`):**
  - `CommitWriter`, `format_commit`, `format_commit_with`, and zero-allocation
    `format_commit_into` / `format_commit_view_into` (`@budget(max_heap_allocs: 0)`), preserving
    explicit `!` markers, `:` vs ` #` separators, LF/CRLF, and folded multi-line footers with
    100% round-trip fidelity.
  - `render_changelog` / `render_changelog_with`: groups commits into deterministic Keep a
    Changelog Markdown sections (`Breaking Changes`, `Features`, `Bug Fixes`, `Performance`,
    `Refactors`, `Documentation`, `Reverts`, `Build & CI`, `Tests & Chores`) with optional release
    heading and SemVer bump hint.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external dependencies**
  (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `parse_commit_view`, `CommitView`, `FooterIter`,
  `LengthPrefixedCommitIter`, `DelimitedCommitIter`, `compute_bump_from_stream`,
  `format_commit_view_into`, and `format_commit_into` all execute with **0 heap allocations**,
  verified under `@budget(max_heap_allocs: 0)` in the Blood BIR VM (including over a full 318.12 KiB
  / 1,360-commit corpus).
- **Property-tested & fuzz-hardened:** 43 tests covering the full upstream `git-conventional 1.1.0`
  suite, `std.Tape` writer-to-parser round-trips, view-vs-owned differential checks, SemVer bump
  monotonicity/commutativity proofs, and arbitrary-byte + Unicode whitespace zero-trap fuzzing.

## Installation

Add `git_conventional` to your `package.blood`:

```blood
Package {
    name: "my_release_tool"
    src: "."
    deps: [
        Dep { name: "git_conventional", git: "https://github.com/Blood-Libs/git-conventional", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parsing an Owned Commit

```blood
let msg: str = "docs(example)!: add tested usage example\n\nDetailed body paragraph.\n\nBREAKING CHANGE: Drop v1 format.\nCo-Authored-By: Lisa Simpson <lisa@example.org>\nCloses #12\n"
let c: git_conventional.Commit = git_conventional.parse_commit(msg)?
assert c.commit_type == git_conventional.DOCS
assert c.is_breaking()
assert c.bump_level() == .Major
assert c.footers.len() == 3u64
```

### Zero-Allocation Parsing & Formatting (`@budget(max_heap_allocs: 0)`)

```blood
let v: git_conventional.CommitView = git_conventional.parse_commit_view(raw_bytes)?
let kind: git_conventional.CommitTypeKind = v.type_kind(raw_bytes)
let bump: git_conventional.BumpLevel = v.bump_level(raw_bytes)

let it: git_conventional.FooterIter = v.footers()
loop {
    let .Some(fv) = it.next(raw_bytes) else { break }
    let tok: [u8] = fv.token(raw_bytes)
    let val: [u8] = fv.value(raw_bytes)
    let _ = (tok, val)
}

let out: [u8; 1024] = [0u8; 1024]
let n: u64 = git_conventional.format_commit_view_into(
    v, raw_bytes, git_conventional.FormatOptions.default(), mut out,
)?
```

### SemVer Bump & Grouped Changelog

```blood
let commits: Vec<git_conventional.Commit> = [
    git_conventional.parse_commit("feat(parser): add NUL stream reader")?,
    git_conventional.parse_commit("fix(writer): preserve bang marker")?,
]
assert git_conventional.compute_bump(commits.view_of()) == .Minor
let md: str = git_conventional.render_changelog(commits.view_of())?
```

## Parity & Coverage vs `git-conventional 1.1.0`

| Feature | `git-conventional 1.1.0` (Rust) | Blood `git_conventional` `0.1.0` | Notes |
|---|---|---|---|
| Summary `<type>[(scope)][!]: <description>` | Yes (`winnow`) | Yes (SIMD zero-alloc) | 100% grammar parity |
| Multi-paragraph body, indented code, fake footers | Yes | Yes | Exact `prior_is_empty` boundary parity |
| Footers `:` / `: ` and ` #`, multi-line folded values | Yes (allocates 2× `Vec`) | **Yes (`FooterIter`, 0 allocs)** | Exact token/separator/trimming parity |
| `BREAKING CHANGE:` / `BREAKING-CHANGE:` + `!` | Yes | Yes | Exact first-breaking-footer precedence |
| LF / CRLF line endings & bare `\r` rejection | Yes | Yes | Exact `winnow::ascii::line_ending` parity |
| Unicode `White_Space` handling | Yes (`char::is_whitespace`) | Yes (all 25 Unicode `White_Space` chars) | Zero-alloc UTF-8 scanner |
| Case-insensitive `Type`, `Scope`, `FooterToken` | Yes (`unicase`) | Yes (`std.Eq`, ASCII + Unicode folding) | Original casing preserved in `.raw` |
| Rich `ErrorKind` + byte offset / line / span | `ErrorKind` (allocates `String`) | **`@derive(Copy)` `ParseError` (0 allocs)** | Includes offset, 1-based line, and `Range` |
| Zero-alloc `CommitView` + batch stream parsers | No (`Commit` allocates `Vec<Footer>`) | **Yes (52B `Copy` view + `u32 LE` / NUL streams)** | Proven under `@budget(max_heap_allocs: 0)` |
| SemVer 2.0.0 `BumpLevel` & `compute_bump` | Not included | **Yes (`strict_spec`, `extended`, `pre_1_0`)** | Single commit, slice, or binary stream |
| Canonical writer & Markdown changelog renderer | `Display` (omits `!` and `: ` space) | **Yes (`CommitWriter`, `format_commit_into`, `render_changelog`)** | Lossless round-trip formatting |
| External dependencies / WASM32 freestanding | 2 runtime crates (`winnow`, `unicase`) | **0 deps**, `caps: []`, `0 unsafe` | 0 host imports on `wasm32-unknown-unknown` |

## Limitations

- **Sans-I/O by design (`caps: []`):** This package operates directly on `[u8]` / `str` buffers
  and never invokes `git` or touches the filesystem. Pipe `git log -z --format=%B` output bytes
  into `DelimitedCommitIter.nul()` / `parse_commits_nul()` or pass individual commit messages from
  a Git repository reader.
- **Maximum commit length for `CommitView`:** `CommitView` packs byte offsets as `u32` to stay
  within 52 bytes (one cache line), supporting individual commit messages up to 4 GiB.
- **Unicode case folding scope:** Case-insensitive equality covers full ASCII plus Latin-1
  Supplement, Greek, and Cyrillic simple lowercase folding; full Unicode multi-character case
  folding (e.g. `ß` <-> `SS`) is not included to keep the library zero-dependency and compact.

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `git-conventional` 1.1.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`5892147084360185247`), ABBA interleaving, and `5×` liveness gates. Full harness and all 237 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 232-git-conventional Benchmark Workload (Conventional Commits v1.0.0 Batch Stream Parser)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.318 ms/call | 0.714 ms/call | **Blood 2.25× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1896 KiB | 2224 KiB | -15% |
| **Native ELF binary** (stripped release) | 161.6 KiB | 316.9 KiB | -49% |
| **Release build time** (cold) | 2.2s | 3.9s | 1.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.366 ms/call | 0.995 ms/call | **Blood 2.72× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 19.7 KiB / **7.3 KiB** | 45.5 KiB / 18.4 KiB | -60% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 11.9 KiB / **5.7 KiB** | 40.3 KiB / 18.6 KiB | -69% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=43 executed=43 passed=43 failed=0 skipped=0 refused=0` (0.97s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.25× faster natively** (`0.318 ms` vs `0.714 ms`) and **Blood is 2.72× faster in WASM32** (-69% `Oz` gz), with `0 unsafe`, `caps: []`, -49% native ELF, and -15% Peak RSS.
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

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE) and
[`NOTICE.md`](NOTICE.md)).
